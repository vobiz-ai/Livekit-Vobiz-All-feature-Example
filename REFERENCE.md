# Reference: LiveKit all-in-one voice agent for Vobiz

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

```
Outbound call placed
         ↓
┌─────────────────────────────────────────────────────┐
│  AMDAgent (tts=None, silent)                        │
│  Waits for first speech → classifies HUMAN/MACHINE  │
│  Silence past AMD_SILENCE_TIMEOUT → MACHINE         │
└──────────────┬──────────────────────────────────────┘
               │ HUMAN                      MACHINE
               ▼                               ▼
┌──────────────────────────┐      ┌────────────────────────┐
│  TriageAgent             │      │  VoicemailAgent        │
│  Collects name + intent  │      │  Speaks message,       │
│  Routes to specialist    │      │  then ctx.shutdown()   │
└──────────────┬───────────┘      └────────────────────────┘
    ┌──────────┼──────────┐
    ▼          ▼          ▼
Sales       Billing    Support
Agent       Agent      Agent
    │          │          │
    └──────────┴──────────┘
               │ Any agent can:
               ├── sip_transfer_to_staff() → SIP REFER to a real number
               └── handoff_to_triage()     → back to TriageAgent

Caller DTMF is captured throughout via room.on("sip_dtmf_received")
Inbound calls (no phone_number in metadata) skip AMD and start at Triage
```

`entrypoint()` starts the session with `AMDAgent` regardless of direction, then branches. If job metadata carries a `phone_number`, it dials out with `wait_until_answered=True` and lets AMD do its work. If not, the call is treated as inbound and `session.update_agent(TriageAgent())` replaces the AMD agent immediately — there is nothing to detect when someone has dialed you.

One ordering detail affects AMD tuning on the outbound path: `session.start()` runs before `create_sip_participant()`, so `AMDAgent.on_enter()` — and therefore the silence timeout — begins counting while the destination is still ringing. Raise `AMD_SILENCE_TIMEOUT` if slow-answering destinations are being classified as machines before anyone has spoken.

## Architecture

Everything lives in one module. The table maps each unit to what it is responsible for.

| Component | Responsibility |
|-----------|----------------|
| `agent.py` | The entire worker: five agents, the transfer helper, the entrypoint, and registration under `agent_name="all-in-one-agent"`. |
| `CallState` (dataclass) | Shared session state — `phone_number`, `caller_name`, `intent`, `account_id`, `amd_result`, `handoff_count`, `dtmf_collected`, `notes`. Reached from any tool via `context.userdata`. |
| `AMDAgent` | Silent classifier (`tts=None`). Waits on `user_speech_committed` or the timeout, records the label in `userdata.amd_result`, and routes to voicemail or triage. Guarded by `self._done` so it fires once. |
| `VoicemailAgent` | Machine path. Speaks `VOICEMAIL_MESSAGE`, sleeps 2 seconds so TTS can drain, then calls `ctx.shutdown()`. |
| `TriageAgent` | Receptionist. Tools: `record_name`, `send_dtmf`, `transfer_to_sales`, `transfer_to_billing`, `transfer_to_support`, `sip_transfer_to_staff`. Its greeting differs on first entry versus a return visit, keyed on `handoff_count`. |
| `SalesAgent` | New accounts, pricing, demos. Tools: `handoff_to_triage`, `sip_transfer_to_staff`. |
| `BillingAgent` | Invoices, payments, refunds, plan changes. Tools: `collect_account_id`, `handoff_to_triage`, `sip_transfer_to_staff`. |
| `SupportAgent` | Configuration, connectivity, call quality, APIs. Tools: `handoff_to_triage`, `sip_transfer_to_staff`. |
| `_resolve_transfer_uri()` | Maps a department name through `DEPARTMENTS` to a number, then builds `sip:number@VOBIZ_SIP_DOMAIN` — or `tel:number` when no SIP domain is configured. |
| `_do_sip_transfer()` | Shared REFER helper. Resolves the URI, finds the SIP participant identity, and issues `TransferSIPParticipantRequest` with `play_dialtone=False`. |
| `entrypoint()` | Builds `CallState`, starts `AgentSession[CallState]`, registers the DTMF listener, then dials out or falls through to the inbound path. |
| `make_call.py` | Dispatch script. Validates E.164, generates a room name, and creates the dispatch with `{"phone_number": ...}` as metadata. |
| `.env.example` | Credential and destination template. Copy to `.env`. |
| `requirements.txt` | Floors for `livekit-agents`, `livekit-api`, the OpenAI, Deepgram, Silero and noise-cancellation plugins, and `python-dotenv`. |

## Running it

Two terminals, both with the virtual environment activated and both in the repository directory.

**Terminal 1 — start the worker.**

```bash
python agent.py start
```

```
INFO  registered worker  agent_name=all-in-one-agent
```

**Terminal 2 — place an outbound call.**

```bash
python make_call.py --to +15550003333
```

```
Agent  : all-in-one-agent
Calling: +15550003333
Room   : all-in-one-agent-15550003333-4821
--------------------------------------------------
Dispatched — ID: AD_xxxxxxxxxxxx
Agent is dialing. Watch the agent terminal for logs.
```

The number must be E.164 and start with `+`; `make_call.py` rejects anything else before contacting LiveKit. There is no `--agent` flag — the name is fixed to `all-in-one-agent` in the script and must match the `agent_name` in `WorkerOptions`.

**Inbound.** Nothing extra to run. Point a Vobiz number at your LiveKit inbound trunk with a dispatch rule targeting `all-in-one-agent`. A job that arrives with no `phone_number` in its metadata skips AMD:

```
INFO  Inbound call — skipping AMD, starting Triage.
```

### Walking the branches

**Human answer, two handoffs.** Pick up, give your name when asked, then say you have a billing question. AMD labels `HUMAN`, triage records the name and calls `transfer_to_billing()`, and `BillingAgent` introduces itself and asks for an account ID. Say you also need technical help — billing calls `handoff_to_triage()`, triage greets you back (the `handoff_count > 0` variant), and routes you on to support.

**Voicemail.** Let the call reach voicemail. AMD returns `MACHINE` — or the timeout fires — and `VoicemailAgent` speaks the message and shuts the job down.

**Caller DTMF.** Press keys on the dialpad once the conversation is live. Each press fires the room listener registered in `entrypoint()` and is appended to `userdata.dtmf_collected`:

```
INFO  DTMF: 1 (code=1)
```

**Sending DTMF into an upstream menu.** Ask the agent to press digits; `TriageAgent.send_dtmf()` publishes them one at a time with a 150 ms gap, which most IVRs need in order to register separate tones.

**SIP transfer to a person.** Say you want to speak to a real person in sales. The specialist calls `sip_transfer_to_staff()`, `_do_sip_transfer()` resolves `sales` through `DEPARTMENTS` to `TRANSFER_SALES`, and LiveKit issues the REFER. Once Vobiz accepts it, the agent is out of the call.

## Feature reference

| Capability | Implementation | Where |
|------------|----------------|-------|
| Machine detection | `asyncio.wait_for(self._detect(), timeout=AMD_SILENCE_TIMEOUT)` plus a one-shot `gpt-4o-mini` classification | `AMDAgent.on_enter` / `_detect` |
| Voicemail drop | `generate_reply(...)` then `asyncio.sleep(2)` then `ctx.shutdown()` | `VoicemailAgent.on_enter` |
| Agent replacement (AMD branch) | `self.session.update_agent(...)` | `AMDAgent._route` |
| Agent handoff (tool-driven) | An `@llm.function_tool` returning `Agent` or `(Agent, str)` | `TriageAgent.transfer_to_*`, `*.handoff_to_triage` |
| Context carry-over | `self.chat_ctx.copy(exclude_instructions=True)` into the next agent | every handoff tool |
| Shared structured state | `AgentSession[CallState]` + `RunContext[CallState].userdata` | `entrypoint`, all tools |
| Receiving DTMF | `@ctx.room.on("sip_dtmf_received")` appending to `state.dtmf_collected` | `entrypoint` |
| Sending DTMF | `local_participant.publish_dtmf(code=…, digit=…)` via the `DTMF_MAP` table, 150 ms apart | `TriageAgent.send_dtmf` |
| SIP cold transfer | `api.TransferSIPParticipantRequest(..., play_dialtone=False)` | `_do_sip_transfer` |
| Transfer URI building | `DEPARTMENTS` lookup, then `sip:<number>@<VOBIZ_SIP_DOMAIN>` or `tel:<number>` | `_resolve_transfer_uri` |
| Telephony audio cleanup | `RoomInputOptions(noise_cancellation=noise_cancellation.BVCTelephony())` | `entrypoint` |
| Inbound fallback | No `phone_number` in metadata → `session.update_agent(TriageAgent())` | `entrypoint` |

### Session state

```python
@dataclass
class CallState:
    phone_number: Optional[str] = None
    caller_name: Optional[str] = None
    intent: Optional[str] = None           # sales / billing / support
    account_id: Optional[str] = None
    amd_result: Optional[str] = None       # "HUMAN" | "MACHINE"
    handoff_count: int = 0
    dtmf_collected: list[str] = field(default_factory=list)
    notes: list[str] = field(default_factory=list)
```

`intent` and `handoff_count` are written by the triage routing tools, `caller_name` by `record_name()`, `account_id` by `collect_account_id()`, `amd_result` by `AMDAgent._route()`, and `dtmf_collected` by the room listener. `notes` is defined and available but nothing writes to it yet — it is the obvious place to hang per-call annotations.

### Code structure

```
agent.py
├── CallState                  — dataclass carried through the whole call
├── _resolve_transfer_uri()    — department/number → sip: or tel: URI
├── SalesAgent                 — handoff_to_triage, sip_transfer_to_staff
├── BillingAgent               — collect_account_id, handoff_to_triage, sip_transfer_to_staff
├── SupportAgent               — handoff_to_triage, sip_transfer_to_staff
├── TriageAgent
│     ├── record_name()
│     ├── send_dtmf()
│     ├── transfer_to_sales() / transfer_to_billing() / transfer_to_support()
│     └── sip_transfer_to_staff(department="support")
├── VoicemailAgent             — message, drain, shutdown
├── AMDAgent
│     ├── on_enter()           — starts the silence timeout
│     ├── _detect()            — first transcript, then LLM classification
│     └── _route()             — records amd_result, update_agent()
├── _do_sip_transfer()         — shared SIP REFER helper
└── entrypoint()               — outbound dial, or inbound straight to Triage
```

### Expected logs

```
INFO  Room: all-in-one-agent-15550003333-4821
INFO  AMD: waiting for first speech (timeout=4.0s)…
INFO  Dialing +15550003333 …
INFO  Call answered — AMD listening…
INFO  AMD first transcript: 'Hello?'
INFO  AMD result: HUMAN
INFO  DTMF: 1 (code=1)
INFO  SIP transfer: sip_+15550003333 → sip:+15550002222@xxxx.sip.vobiz.ai
```

### Customising

**Add a specialist.** Copy `SalesAgent`: give it instructions, an `on_enter()` greeting, a `handoff_to_triage()` back-door, and a `sip_transfer_to_staff()`. Then add a matching `transfer_to_X()` tool on `TriageAgent` and an entry in `DEPARTMENTS`.

**Change the AMD aggressiveness.**

```bash
AMD_SILENCE_TIMEOUT=2.0   # decides sooner
AMD_SILENCE_TIMEOUT=6.0   # more patient with long greetings and slow ring
```

**Replace the AMD classifier.** `_detect()` produces a label from a transcript. Swap the `session.llm.chat(...)` block for a call to a dedicated detection service and set `label` to `"HUMAN"` or `"MACHINE"`; nothing downstream changes.

**Skip AMD entirely.** Start the session on `TriageAgent(ctx)` instead of `AMDAgent(ctx)` in `entrypoint()` — the inbound path already does exactly this.
