# LiveKit all-in-one voice agent for Vobiz

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/livekit-vobiz-all-feature-example)

Run one LiveKit AI agent that combines answering machine detection, triage, specialist handoffs, DTMF and transfers to a person, carrying the caller's details through every step.

**Built with:** Python, LiveKit Agents, a Vobiz SIP trunk, OpenAI `gpt-4o-mini` and `tts-1`, Deepgram `nova-3`

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="One LiveKit worker answers or places calls through Vobiz, checks for voicemail, routes the caller between five agents and can transfer them to a person.">
</picture>

1. An outbound call goes through the Vobiz trunk. An inbound call skips machine detection and starts at triage.
2. The phone network delivers the call to Vobiz.
3. `AMDAgent` listens and decides person or machine. A machine gets `VoicemailAgent`; a person gets `TriageAgent`, which routes them to the sales, billing or support agent, carrying the `CallState` and the conversation.
4. When the caller needs a person, any agent can call `sip_transfer_to_staff`, and LiveKit sends a SIP REFER.
5. Vobiz connects the caller to the staff number, and the agent leaves the call.
6. The phone network rings the phone.

Agent handoffs happen inside the LiveKit session, so they're instant and invisible on the call. A SIP transfer is final: the agent leaves the call for good. The agent also records caller key presses, and can press keys in another company's phone menu with `send_dtmf`.

## Before you start

- Python 3.10 or newer.
- A [LiveKit Cloud](https://cloud.livekit.io) project, or a self-hosted LiveKit server.
- A Vobiz outbound SIP trunk, and a LiveKit outbound trunk (`ST_…`) that points at it. See [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit).
- An OpenAI API key and a Deepgram API key.
- Staff numbers you can ring, to test transfers.

No tunnel or public URL is needed: the worker connects out to LiveKit.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Livekit-Vobiz-All-feature-Example.git
cd Livekit-Vobiz-All-feature-Example
```

### 2. Install the dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python agent.py download-files
```

The last command downloads the Silero VAD model, so the first call isn't delayed.

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Set the three `TRANSFER_*` numbers to phones you can answer. Run every command from the repo folder: the scripts load `.env` from the current directory.

### 4. Start the agent worker

```bash
python agent.py start
```

The worker registers with LiveKit as `all-in-one-agent`. Leave it running.

### 5. Place a call

In a second terminal, in the same folder:

```bash
python make_call.py --to +91XXXXXXXXXX
```

The number must be in E.164 format, starting with `+`. For inbound calls, route a Vobiz number to a LiveKit inbound trunk with a dispatch rule for `all-in-one-agent` instead.

### 6. Test it

1. Answer the call, give your name and say you have a billing question: the billing agent asks for your account ID.
2. Say you also need technical help: billing hands you back to triage, which welcomes you back and sends you to support.
3. Ask to speak to a real person in sales: the call rings through to `TRANSFER_SALES`.
4. Call a number that goes to voicemail: the agent leaves `VOICEMAIL_MESSAGE` and hangs up.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `LIVEKIT_URL` | Yes | None | LiveKit project URL, such as `wss://your-project.livekit.cloud`. |
| `LIVEKIT_API_KEY` | Yes | None | LiveKit API key. |
| `LIVEKIT_API_SECRET` | Yes | None | LiveKit API secret. |
| `OPENAI_API_KEY` | Yes | None | Used for the LLM (`gpt-4o-mini`) and speech (`tts-1`). |
| `DEEPGRAM_API_KEY` | Yes | None | Used for speech-to-text (`nova-3`). |
| `OUTBOUND_TRUNK_ID` | For outbound calls | None | The LiveKit outbound trunk ID (`ST_…`) that points at your Vobiz trunk. |
| `VOBIZ_SIP_DOMAIN` | For transfers | Empty | Your Vobiz SIP domain, such as `xxxx.sip.vobiz.ai`. Transfers go to `sip:<number>@<domain>`; left empty, the agent falls back to a `tel:` URI, which your trunk may not accept. |
| `TRANSFER_SALES` | No | `+15550001111` | Where a sales transfer goes. The default is a placeholder: replace it. |
| `TRANSFER_BILLING` | No | `+15550002222` | Where a billing transfer goes. |
| `TRANSFER_SUPPORT` | No | `+15550003333` | Where a support transfer goes, and the default when no department is named. |
| `AMD_SILENCE_TIMEOUT` | No | `4.0` | Seconds to wait for the first words before treating the call as a machine. |
| `VOICEMAIL_MESSAGE` | No | A short callback message | What the agent says to a voicemail machine. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `make_call.py` prints `ERROR: Missing LIVEKIT_URL / LIVEKIT_API_KEY / LIVEKIT_API_SECRET in .env` | `load_dotenv(".env")` resolves relative to the working directory, so the file was not found. | Run from the repository directory and confirm `.env` exists (`cp .env.example .env`). |
| `ERROR: Phone number must start with + (E.164 format)` | `make_call.py` validates before dispatching. | Pass the full international form, e.g. `--to +15550003333`. |
| Every call goes straight to `Inbound call — skipping AMD, starting Triage.` even when dialing out | `entrypoint()` only dials when `phone_number` is present in `ctx.job.metadata`, and the JSON parse is wrapped in a bare `except`. A malformed or missing metadata payload silently becomes `None`. | Dispatch with `make_call.py`, which sets `metadata=json.dumps({"phone_number": phone})`. Hand-built dispatches must use the same key. |
| The outbound call never connects, or `create_sip_participant` errors | `OUTBOUND_TRUNK_ID` is unset, belongs to a different LiveKit project, or the Vobiz trunk does not permit the destination. | Check the `ST_…` ID against the project you are connected to and confirm the destination is allowed on the trunk. See [Vobiz outbound trunks](https://www.vobiz.ai/docs/platform/sip/outbound-trunks). |
| A live person is repeatedly labeled `MACHINE` | The silence window starts at session start, before the destination answers, so ring time counts against it. | Raise `AMD_SILENCE_TIMEOUT`; 6.0 is a reasonable starting point for slow-ringing destinations. |
| Log shows `AMD LLM failed (…) — defaulting to HUMAN` | The one-shot classification raised — usually an invalid or rate-limited `OPENAI_API_KEY`, or an installed `livekit-agents` whose chat-context API differs from the call in `_detect()`. | Check the key and quota, and confirm the installed version satisfies the `>=1.5.0` floor in `requirements.txt`. Failing to the human path is deliberate. |
| Tool returns `Transfer failed: could not identify SIP participant.` | `userdata.phone_number` is empty and the room has no remote participants to fall back on — typically a transfer attempted before the SIP leg joined. | Only offer transfer once the caller is connected; on inbound, confirm the SIP participant is in the room. |
| SIP transfer is rejected by the trunk | `VOBIZ_SIP_DOMAIN` is empty, so `_resolve_transfer_uri()` produced a `tel:` URI rather than a `sip:` one, or the destination is not permitted for REFER. | Set `VOBIZ_SIP_DOMAIN`, and check the destination number against your trunk configuration. |
| Transfer connects to the wrong department, or to a documentation number | `DEPARTMENTS` falls back to the built-in `+1555…` placeholders when the `TRANSFER_*` variables are unset. | Set `TRANSFER_SALES`, `TRANSFER_BILLING` and `TRANSFER_SUPPORT` in `.env`. |
| `send_dtmf` returns `Cannot send DTMF: no local participant.` | The session had no room reference at the moment the tool ran. | Call it after the session is fully started and the caller is in the room. |
| The voicemail message is cut off | `VoicemailAgent.on_enter()` waits a fixed 2 seconds before `ctx.shutdown()`. | Shorten `VOICEMAIL_MESSAGE` or increase the `asyncio.sleep(2)`. |
| Worker runs but no dispatch arrives | The `agent_name` in `WorkerOptions` and in `make_call.py` must match, and both processes must point at the same LiveKit project. | Both ship as `all-in-one-agent`. If you rename one, rename the other, and check both are using the same `LIVEKIT_URL`. |

## Before you go to production

- **Credentials belong only in `.env`,** which `.gitignore` excludes. `.env.example` holds placeholders. Rotate any key that reaches a commit.
- **`CallState` accumulates personal data** — caller name, account ID, dialed number, DTMF digits. It lives in process memory for the duration of the call and is discarded when the job ends. Anything you add that persists it becomes a data-retention decision.
- **DTMF digits are captured indiscriminately.** `sip_dtmf_received` appends every keypress to `dtmf_collected` and logs it. If a caller ever types a card number or a PIN into this call, it will be in your logs. Redact or stop capturing before using this in a payment flow.
- **Transcripts pass through third parties** — Deepgram for speech-to-text, OpenAI for every agent turn and the AMD classification. Confirm this is acceptable for your data obligations before dialing real customers.
- **Transfer destinations come from the environment.** Anyone who can set `TRANSFER_*` can redirect live calls. Treat `.env` as a controlled configuration surface in any shared deployment.
- **Outbound dialing is regulated,** and the rules on calling hours, consent and disclosure vary by jurisdiction. Keep the agents identifying themselves on answer.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/livekit-vobiz-all-feature-example)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [LiveKit answering machine detection agent](https://github.com/vobiz-ai/Livekit-Vobiz-Machine-Detection-Agent-example): machine detection on its own.
- [LiveKit agent-to-agent handoff on a live call](https://github.com/vobiz-ai/Vobiz-Livekit-Agent-to-Agent-Handoff-Example): agent handoffs on their own.
- [LiveKit call transfer: send callers to staff](https://github.com/vobiz-ai/Vobiz-Livekit-Call-Transfer-Example): transfers to a person on their own.
- [LiveKit and Vobiz: real-time AI calls on SIP](https://www.vobiz.ai/docs/integrations/livekit): set up the Vobiz and LiveKit trunks.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Livekit-Vobiz-All-feature-Example/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
