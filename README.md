# Vobiz + LiveKit — All-in-One Voice Agent

A single LiveKit worker that combines answering machine detection, multi-agent triage and handoff, DTMF in both directions, and SIP transfer to a human, running over a Vobiz SIP trunk.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LiveKit Agents](https://img.shields.io/badge/LiveKit%20Agents-1.5%2B-1FD5A6)](https://docs.livekit.io/agents/)
[![Docs](https://img.shields.io/badge/Docs-docs.vobiz.ai-0B7285)](https://docs.vobiz.ai)

---

## Overview

The other examples in this series each demonstrate one telephony capability in isolation: a transfer, a menu, a handoff, a detection step. Real call flows are not built that way. A single call routinely needs several of them in sequence — decide who picked up, find out what they want, move them between skill sets, and eventually put them through to a person — and the interesting engineering problem is how those pieces compose without losing the caller's context between them.

This repository is the composed version. One worker, one `agent.py`, and a call that can pass through five distinct agents while carrying the same state object the whole way. `AMDAgent` listens in silence and decides human or machine. On a machine it hands to `VoicemailAgent`, which leaves one message and ends the job. On a human it hands to `TriageAgent`, which takes a name, works out the intent, and routes to `SalesAgent`, `BillingAgent` or `SupportAgent`. Every specialist can hand back to triage for re-routing, and every one of them — triage included — can end the automation entirely by issuing a SIP transfer to a real member of staff.

Two mechanisms hold it together, and they are worth separating because they are often confused. The first is **agent replacement inside the session**: `session.update_agent(...)` for the AMD branch, and returning an `Agent` (or an `(Agent, str)` tuple) from an `@llm.function_tool` for the triage and specialist handoffs. These are cheap, instantaneous, and invisible to the caller — nothing happens on the SIP leg at all. The second is **SIP transfer**: `_do_sip_transfer()` sends a `TransferSIPParticipantRequest`, LiveKit emits a `REFER` on the Vobiz trunk, and the caller is re-routed to a staff number on the PSTN. That one is terminal — the agent leaves the call for good.

Context survives every one of these transitions because the session is typed as `AgentSession[CallState]`. The `CallState` dataclass — name, intent, account ID, AMD result, handoff count, collected DTMF, notes — is created once in `entrypoint()` and reached from any tool through `context.userdata`. The conversation history moves too: each handoff passes `self.chat_ctx.copy(exclude_instructions=True)` into the next agent's constructor, so the new agent inherits what was said but not the previous agent's persona. That pairing — shared structured state plus inherited transcript minus inherited instructions — is the pattern that makes multi-agent phone calls feel like one continuous conversation rather than a series of restarts.

By the end of this walkthrough you will have a worker registered with LiveKit under the agent name `all-in-one-agent`, able to take an inbound call or place an outbound one through your Vobiz trunk, and to move a caller across five agents and out to a human without dropping a word of context.

## What you can build with it

- **A complete front line for a small business.** One number that answers every call, identifies the caller, handles the routine questions itself, and puts everything else through to the right person.
- **Outbound campaigns that only speak to people.** AMD suppresses the pitch on voicemail and leaves a fixed message instead, while live answers flow straight into triage and qualification.
- **Tiered support that escalates cleanly.** The support specialist troubleshoots, and when it runs out of road it transfers the live call to an engineer — with the account ID already collected.
- **After-hours coverage with a real escape hatch.** The agent takes the call, decides what is urgent, and cold-transfers genuine emergencies to an on-call mobile.
- **A dialler that navigates gatekeeper menus.** `send_dtmf()` lets the agent push digits into an upstream IVR before the human conversation begins.
- **A reference implementation to cut down.** Start from the full flow and delete the branches you do not need — that is usually faster than assembling four separate examples.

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

`entrypoint()` starts the session with `AMDAgent` regardless of direction, then branches. If job metadata carries a `phone_number`, it dials out with `wait_until_answered=True` and lets AMD do its work. If not, the call is treated as inbound and `session.update_agent(TriageAgent())` replaces the AMD agent immediately — there is nothing to detect when someone has dialled you.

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

## Prerequisites

- **Python 3.10 or newer**, as required by `livekit-agents` 1.5.
- **A LiveKit Cloud project** (or self-hosted server) for `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`.
- **A Vobiz account with a SIP trunk.** Outbound needs the LiveKit outbound trunk ID (`ST_…`) pointing at your Vobiz trunk; the inbound path needs a Vobiz number routed to a LiveKit inbound trunk and dispatch rule. See the [Vobiz + LiveKit integration guide](https://docs.vobiz.ai/integrations/livekit).
- **An OpenAI API key** — `gpt-4o-mini` for every agent and for AMD classification, `tts-1` for speech.
- **A Deepgram API key** — `nova-3` in `multi` language mode for speech-to-text.
- **Staff numbers you can actually ring**, if you intend to exercise SIP transfer. The defaults in `.env.example` are documentation numbers and will not connect.

No tunnel or public URL is needed; the worker dials out to LiveKit.

## Setup

1. **Clone the repository.**

   ```bash
   git clone https://github.com/vobiz-ai/Livekit-Vobiz-All-feature-Example.git
   cd Livekit-Vobiz-All-feature-Example
   ```

2. **Create and activate a virtual environment.**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate          # Windows: .venv\Scripts\activate
   ```

3. **Install the dependencies.**

   ```bash
   pip install -r requirements.txt
   ```

4. **Create your `.env`.**

   ```bash
   cp .env.example .env
   ```

5. **Fill in the credentials and destinations.** Set the LiveKit, OpenAI and Deepgram values, your Vobiz `OUTBOUND_TRUNK_ID` and `VOBIZ_SIP_DOMAIN`, and the three `TRANSFER_*` numbers. Both `agent.py` and `make_call.py` call `load_dotenv(".env")` with a relative path, so `.env` must live in this directory and every command below must be run from here.

6. **Warm the Silero VAD cache** so the first call is not delayed by a model download:

   ```bash
   python agent.py download-files
   ```

## Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `LIVEKIT_URL` | Yes | — | LiveKit server WebSocket URL, e.g. `wss://your-project.livekit.cloud`. Read by `make_call.py` and by the agents CLI at worker registration. |
| `LIVEKIT_API_KEY` | Yes | — | LiveKit API key. Same two consumers. |
| `LIVEKIT_API_SECRET` | Yes | — | LiveKit API secret. Same two consumers. |
| `OPENAI_API_KEY` | Yes | — | Read by the `openai` plugin for `openai.LLM(model="gpt-4o-mini")` and `openai.TTS(model="tts-1", voice="alloy")`. |
| `DEEPGRAM_API_KEY` | Yes | — | Read by the `deepgram` plugin for `deepgram.STT(model="nova-3", language="multi")`. |
| `OUTBOUND_TRUNK_ID` | For outbound | — | LiveKit outbound SIP trunk ID (`ST_…`) for your Vobiz trunk, passed as `sip_trunk_id` to `CreateSIPParticipantRequest`. |
| `VOBIZ_SIP_DOMAIN` | For SIP transfer | `""` (empty) | Your Vobiz SIP domain, e.g. `xxxx.sip.vobiz.ai`. Used by `_resolve_transfer_uri()` to build `sip:<number>@<domain>`. If left empty the helper falls back to a `tel:` URI, which your trunk may not accept. |
| `TRANSFER_SALES` | No | `+15550001111` | Destination for a sales SIP transfer. Documentation number by default — replace it. |
| `TRANSFER_BILLING` | No | `+15550002222` | Destination for a billing SIP transfer. |
| `TRANSFER_SUPPORT` | No | `+15550003333` | Destination for a support SIP transfer, and the department `TriageAgent.sip_transfer_to_staff()` uses when the model supplies none. |
| `AMD_SILENCE_TIMEOUT` | No | `4.0` | Seconds to wait for first speech before assuming voicemail. Parsed with `float()`, so it must be numeric. |
| `VOICEMAIL_MESSAGE` | No | `Hello, this is Vobiz calling. Please call us back at your convenience. Thank you.` | Text `VoicemailAgent` delivers verbatim on the machine path. |

`.env.example` also ships a `DEFAULT_TRANSFER_NUMBER` line. The code does not read it — the fallback for an unspecified department is the `"support"` default on `TriageAgent.sip_transfer_to_staff()`, which resolves through `TRANSFER_SUPPORT`. Set `TRANSFER_SUPPORT` if you want to change that behaviour.

`.env` is covered by `.gitignore`. Keep it that way.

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

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `make_call.py` prints `ERROR: Missing LIVEKIT_URL / LIVEKIT_API_KEY / LIVEKIT_API_SECRET in .env` | `load_dotenv(".env")` resolves relative to the working directory, so the file was not found. | Run from the repository directory and confirm `.env` exists (`cp .env.example .env`). |
| `ERROR: Phone number must start with + (E.164 format)` | `make_call.py` validates before dispatching. | Pass the full international form, e.g. `--to +15550003333`. |
| Every call goes straight to `Inbound call — skipping AMD, starting Triage.` even when dialling out | `entrypoint()` only dials when `phone_number` is present in `ctx.job.metadata`, and the JSON parse is wrapped in a bare `except`. A malformed or missing metadata payload silently becomes `None`. | Dispatch with `make_call.py`, which sets `metadata=json.dumps({"phone_number": phone})`. Hand-built dispatches must use the same key. |
| The outbound call never connects, or `create_sip_participant` errors | `OUTBOUND_TRUNK_ID` is unset, belongs to a different LiveKit project, or the Vobiz trunk does not permit the destination. | Check the `ST_…` ID against the project you are connected to and confirm the destination is allowed on the trunk. See [Vobiz outbound trunks](https://docs.vobiz.ai/platform/sip/outbound-trunks). |
| A live person is repeatedly labelled `MACHINE` | The silence window starts at session start, before the destination answers, so ring time counts against it. | Raise `AMD_SILENCE_TIMEOUT`; 6.0 is a reasonable starting point for slow-ringing destinations. |
| Log shows `AMD LLM failed (…) — defaulting to HUMAN` | The one-shot classification raised — usually an invalid or rate-limited `OPENAI_API_KEY`, or an installed `livekit-agents` whose chat-context API differs from the call in `_detect()`. | Check the key and quota, and confirm the installed version satisfies the `>=1.5.0` floor in `requirements.txt`. Failing to the human path is deliberate. |
| Tool returns `Transfer failed: could not identify SIP participant.` | `userdata.phone_number` is empty and the room has no remote participants to fall back on — typically a transfer attempted before the SIP leg joined. | Only offer transfer once the caller is connected; on inbound, confirm the SIP participant is in the room. |
| SIP transfer is rejected by the trunk | `VOBIZ_SIP_DOMAIN` is empty, so `_resolve_transfer_uri()` produced a `tel:` URI rather than a `sip:` one, or the destination is not permitted for REFER. | Set `VOBIZ_SIP_DOMAIN`, and check the destination number against your trunk configuration. |
| Transfer connects to the wrong department, or to a documentation number | `DEPARTMENTS` falls back to the built-in `+1555…` placeholders when the `TRANSFER_*` variables are unset. | Set `TRANSFER_SALES`, `TRANSFER_BILLING` and `TRANSFER_SUPPORT` in `.env`. |
| `send_dtmf` returns `Cannot send DTMF: no local participant.` | The session had no room reference at the moment the tool ran. | Call it after the session is fully started and the caller is in the room. |
| The voicemail message is cut off | `VoicemailAgent.on_enter()` waits a fixed 2 seconds before `ctx.shutdown()`. | Shorten `VOICEMAIL_MESSAGE` or increase the `asyncio.sleep(2)`. |
| Worker runs but no dispatch arrives | The `agent_name` in `WorkerOptions` and in `make_call.py` must match, and both processes must point at the same LiveKit project. | Both ship as `all-in-one-agent`. If you rename one, rename the other, and check both are using the same `LIVEKIT_URL`. |

## Security notes

- **Credentials belong only in `.env`,** which `.gitignore` excludes. `.env.example` holds placeholders. Rotate any key that reaches a commit.
- **`CallState` accumulates personal data** — caller name, account ID, dialled number, DTMF digits. It lives in process memory for the duration of the call and is discarded when the job ends. Anything you add that persists it becomes a data-retention decision.
- **DTMF digits are captured indiscriminately.** `sip_dtmf_received` appends every keypress to `dtmf_collected` and logs it. If a caller ever types a card number or a PIN into this call, it will be in your logs. Redact or stop capturing before using this in a payment flow.
- **Transcripts pass through third parties** — Deepgram for speech-to-text, OpenAI for every agent turn and the AMD classification. Confirm this is acceptable for your data obligations before dialling real customers.
- **Transfer destinations come from the environment.** Anyone who can set `TRANSFER_*` can redirect live calls. Treat `.env` as a controlled configuration surface in any shared deployment.
- **Outbound dialling is regulated,** and the rules on calling hours, consent and disclosure vary by jurisdiction. Keep the agents identifying themselves on answer.

## Roadmap

> Planned improvements to this example. Ideas and pull requests are welcome —
> open an issue to discuss anything here.

- [ ] Start the AMD window when the call is answered rather than at session start, so ring time stops counting against `AMD_SILENCE_TIMEOUT`.
- [ ] Persist `CallState` to a store at end of call — everything is in-memory today and disappears with the job.
- [ ] Post a structured call summary (AMD result, intent, handoff count, transfer outcome) to a webhook so results reach a CRM.
- [ ] Replace `session._job_ctx` in `_do_sip_transfer()` with a supported way of reaching the job context, so the helper does not depend on a private attribute.
- [ ] Add a warm-transfer option alongside the existing cold transfer, for cases where the destination needs briefing first.
- [ ] Cap `handoff_count` and add a fallback so a caller cannot be bounced between triage and specialists indefinitely.
- [ ] Add unit tests for `_resolve_transfer_uri()`, `AMDAgent._route()` and the triage routing tools; there are none today.
- [ ] Redact DTMF from logs by default, keeping full capture behind an explicit opt-in.

## Related examples

This repository is the composed version of the LiveKit + Vobiz series. Each of the examples below isolates one capability, which usually makes it the better place to start when you are learning a single mechanism.

| Example | What it demonstrates |
|---------|----------------------|
| [Livekit-vobiz-inbound](https://github.com/vobiz-ai/Livekit-vobiz-inbound) | Answering inbound calls on a Vobiz number with a LiveKit agent — the smallest starting point. |
| [LiveKit-Vobiz-Outbound](https://github.com/vobiz-ai/LiveKit-Vobiz-Outbound) | Placing outbound calls through a Vobiz trunk and dispatching an agent into the room. |
| [Vobiz-Livekit-Call-Transfer-Example](https://github.com/vobiz-ai/Vobiz-Livekit-Call-Transfer-Example) | SIP cold transfer (REFER) from an agent to a department or an arbitrary E.164 number. |
| [Vobiz-Livekit-IVR-DTMF-Example](https://github.com/vobiz-ai/Vobiz-Livekit-IVR-DTMF-Example) | A multi-level phone menu navigated by both DTMF keypresses and speech. |
| [Vobiz-Livekit-Agent-to-Agent-Handoff-Example](https://github.com/vobiz-ai/Vobiz-Livekit-Agent-to-Agent-Handoff-Example) | Tool-driven handoff between specialist agents with conversation context carried across. |
| [Livekit-Vobiz-Machine-Detection-Agent-example](https://github.com/vobiz-ai/Livekit-Vobiz-Machine-Detection-Agent-example) | Answering machine detection on its own, with separate human and voicemail paths. |
| [Livekit-Vobiz-Webhook-Integration-Example](https://github.com/vobiz-ai/Livekit-Vobiz-Webhook-Integration-Example) | Emitting call events to a webhook endpoint and writing the outcome into a CRM. |
| [Livekit-Vobiz-Post-Call-Analysis](https://github.com/vobiz-ai/Livekit-Vobiz-Post-Call-Analysis) | Transcription, summarisation and analysis of a call once it has ended. |

## Contributing

Issues and pull requests are welcome. Before opening a pull request:

```bash
source .venv/bin/activate
pip install -r requirements.txt
python -m compileall agent.py make_call.py    # syntax check
python agent.py console                       # smoke-test the conversation locally
```

Please keep changes scoped to one concern, avoid committing anything from `.env`, and mask any real phone numbers in examples and log excerpts.

## References

- [LiveKit — agent handoffs](https://docs.livekit.io/agents/logic/agents-handoffs/)
- [LiveKit — cold transfer](https://docs.livekit.io/telephony/features/transfers/cold/)
- [LiveKit — DTMF](https://docs.livekit.io/telephony/features/dtmf/)
- [LiveKit — Python API reference](https://docs.livekit.io/reference/python/livekit/agents/)
- [Vobiz + LiveKit integration guide](https://docs.vobiz.ai/integrations/livekit)
- [Vobiz SIP trunking overview](https://docs.vobiz.ai/platform/sip/overview)
- [Vobiz outbound trunks](https://docs.vobiz.ai/platform/sip/outbound-trunks)

## License

Released under the [MIT License](./LICENSE) © Vobiz.

MIT is permissive: you may use, modify, and redistribute this code, including in
closed-source commercial products, provided the copyright notice and licence text
are retained. There is no warranty. If your organisation needs a different
licensing arrangement, contact [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

## Built by Team Vobiz

[Vobiz](https://vobiz.ai) is a programmable voice and SIP-trunking platform for
voice APIs, SIP trunking, and AI voice agents. This repository is built and
maintained by the Vobiz team.

**Maintainer:** Piyush Sahoo — [piyush@vobiz.ai](mailto:piyush@vobiz.ai) · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)

Questions, or want to talk through an integration? Open an issue on this repo,
or reach out directly at [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

**Useful links:** [Docs](https://docs.vobiz.ai) · [API reference](https://docs.vobiz.ai/api-reference) · [Sign up](https://vobiz.ai)
