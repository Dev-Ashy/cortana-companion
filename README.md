# Ggirl AI Companion

![Ggirl portrait](src/portrait_images/ggirl_portrait.png)

A personalized voice AI companion built with [LiveKit Agents](https://docs.livekit.io) for Python — talk to her in real time, and she remembers you: persistent memory across conversations, diarized speech-to-text, and speaker recognition that greets returning users by name.

> Snapshot copy created 2026-12-12 from a local checkout (original remote: `ruxakK/cortana_companion`), based on LiveKit's Cortana tutorial and the `agent-starter-python` template. Source only — dependencies, caches, local `.env.local`, `speakers.json`, and downloaded models (`.models/`) are excluded.

## Features

- **Low-latency voice chat** — realtime agent session over LiveKit (`AgentServer` + `@server.rtc_session()` in `src/agent.py`), with Silero VAD prewarming and a multilingual smart-turn detector so interruptions feel natural.
- **Persistent memory (Mem0)** — on shutdown, the chat context is cleaned and saved via Mem0's `AsyncMemoryClient`; on startup the memory is injected back into the chat context, so she remembers previous conversations.
- **Speaker recognition (Speechmatics)** — STT runs with diarization and speaker-active formatting (`<S1>…</S1>`). When an unnamed speaker introduces themselves, the `assign_name_2_speaker_ids` function tool (`src/tools.py`) enrolls their name against their speaker IDs and persists them to `src/speakers.json`; returning speakers are then greeted by name ("Hello {name}, nice to see you back!").
- **Noise cancellation** — LiveKit's noise-cancellation plugin is attached to the audio track.
- **Visual avatar (asset included)** — `src/portrait_images/ggirl_portrait.png` is the companion portrait. The Hedra avatar integration is present but currently commented out in `src/agent.py`; uncomment the `hedra` plugin import to enable the animated avatar.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Python ≥3.10, <3.15 |
| Voice agent framework | LiveKit Agents `~=1.4` (extras: `hedra`, `images`, `silero`, `speechmatics`, `turn-detector`) |
| Speech-to-text | Speechmatics (smart-turn mode, diarization, known-speaker matching) |
| Turn detection / VAD | LiveKit multilingual smart-turn model + Silero VAD (models fetched by `download-files`) |
| Memory | Mem0 (`mem0ai`) |
| Noise cancellation | `livekit-plugins-noise-cancellation` |
| Package management | `uv` (see `pyproject.toml` / `uv.lock`) |
| Dev tools | Ruff (lint/format), pytest + pytest-asyncio (`tests/test_agent.py`) |
| Container | `Dockerfile` included |

## Setup

1. **Install dependencies** (managed by [`uv`](https://docs.astral.sh/uv/)):

   ```bash
   uv sync
   uv run src/agent.py download-files   # fetch VAD / turn-detector models into .models/
   ```

2. **Configure environment** — copy `.env.example` to `.env.local` and fill in your keys (`.env.local` is git-ignored; never commit it):

   | Variable | Where to get it |
   | --- | --- |
   | `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | [LiveKit Cloud](https://cloud.livekit.io) |
   | `OPENAI_API_KEY` | [OpenAI Platform](https://platform.openai.com) |
   | `CARTESIA_API_KEY` | [Cartesia](https://play.cartesia.ai) |
   | `SPEECHMATICS_API_KEY` | [Speechmatics](https://portal.speechmatics.com) |
   | `MEM0_API_KEY` | [Mem0](https://mem0.ai) |
   | `HEDRA_API_KEY` | [Hedra](https://www.hedra.com) |

## Running

```bash
uv run src/agent.py dev        # development worker (hot reload)
uv run src/agent.py console    # chat with the agent in your terminal
```

To deploy to LiveKit Cloud, use the LiveKit CLI: `lk agent create` (see `taskfile.yaml` for the template's task definitions: `task install`, `task dev`).

## Tests & linting

```bash
uv run pytest                  # tests/test_agent.py (asyncio_mode = auto)
uv run ruff check
uv run ruff format
```

## Project structure

```
cortana_companion/
├── src/
│   ├── agent.py                    # AgentServer, Ggirl instructions, Mem0 memory load/save, session wiring
│   ├── tools.py                    # Speechmatics STT config + assign_name_2_speaker_ids enrollment tool
│   ├── portrait_images/
│   │   └── ggirl_portrait.png      # companion avatar portrait
│   └── speakers.json               # runtime-generated speaker enrollments (not committed)
├── tests/test_agent.py
├── .github/workflows/              # ruff.yml, tests.yml, template-check.yml
├── .agents/skills/, .claude/skills/# LiveKit Agents skill docs for coding assistants
├── .models/                       # silero_vad.onnx, smart-turn-v3.1-cpu.onnx (downloaded, not committed)
├── AGENTS.md / CLAUDE.md / GEMINI.md
├── taskfile.yaml                   # Taskfile tasks (install, dev)
├── Dockerfile
├── pyproject.toml / uv.lock
└── LICENSE                         # MIT © LiveKit, Inc.
```

## Notes

- **Speaker enrollment is local state.** `src/speakers.json` is written at runtime when a user gives their name; it is not part of this snapshot. Enrollments are per-machine.
- **Models are downloaded, not vendored.** Run `uv run src/agent.py download-files` once after `uv sync` to fetch the Silero VAD and smart-turn ONNX models into `.models/`.
- **Avatar is opt-in.** The Hedra animated-avatar code path exists in `src/agent.py` but is commented out; the portrait asset is included either way.
- This project originated from LiveKit's starter/Cortana materials — see `AGENTS.md` in-repo for LiveKit-specific development guidance (including the [`lk docs`](https://docs.livekit.io/intro/basics/cli/) CLI).

## License

MIT — see [`LICENSE`](LICENSE) (© LiveKit, Inc.). Original upstream: `ruxakK/cortana_companion`.
