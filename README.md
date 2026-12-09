# Bharath Gowda

**Software Engineer · AI infrastructure and backend systems**

Tempe, Arizona · B.S. Computer Science, Arizona State University (2026) · Open to full-time roles

I build the plumbing around AI agents: tools that carry context from one agent to another, and backend services that put models to work on real tasks. I work mostly in Swift and Python, use Claude Code and Codex daily, and own the design, review and testing of what I ship.

## Selected work

### [CrossPoint](https://github.com/bgowda14/CrossPoint)

Move a Claude Code conversation to Codex and back without losing context. Open source, Apache-2.0, public alpha.

- Switches by hand or automatically when a usage limit is confirmed, keeping messages, images, project state and unfinished work.
- Only one agent edits at a time (explicit execution ownership). Git checkpoints leave the branch, index and stash alone. A background job recovers handoffs that were interrupted.
- Local state in SQLite, per-project consent before anything is shared, no telemetry.
- 75 automated tests run in CI on macOS. Lifecycle hooks add under 10 ms per action (median, measured). Switches took 1.5–3.7 s in live runs.
- Fallback and return were tested with simulated usage limits. A handoff at genuine quota exhaustion has not been observed yet.

`Swift` `SQLite` `macOS` `Claude Code hooks` `Codex app-server`

### [Personal AI Phone Assistant](https://github.com/bgowda14/personal-ai-phone-assistant)

Screens incoming calls on my own number: an AI asks who is calling and why, then a rule engine puts the call through, takes a message or hangs up.

- Twilio Programmable Voice webhooks with request-signature verification; the caller is classified while still on the line using OpenAI structured outputs.
- Routing rules depend on my current status, the caller's type and urgency, with fixed safety rules for spam and urgent calls.
- Degrades instead of failing: if OpenAI is down the call still completes, a database error ends in a normal apology, and an unreachable backend falls back to Twilio ringing my phone directly.
- Deployed as a container on AWS Lambda; a React Native app shows each call with its summary and transcript.
- Built for personal use. It has no automated test suite yet.

`Python` `FastAPI` `PostgreSQL` `Twilio` `React Native` `AWS Lambda` `Docker`

### [Astra](https://github.com/bgowda14/astra)

A home assistant spoken to through an iPhone or Mac: SwiftUI clients talk over Tailscale to a FastAPI server on a Linux machine. On-device speech recognition with a wake phrase, SQLite memory with local embeddings, smart lights and TV control, calendar and reminders. An early prototype built for one home, so expect to adapt it before it runs in yours. Open source, Apache-2.0.

`Swift` `Python` `FastAPI` `SQLite`

## Engineering focus

- **AI agent tooling:** moving state between agents safely, detecting provider limits, recovering from partial failure.
- **Backend services:** webhooks, structured model output, routing rules, graceful degradation.
- **Native apps:** SwiftUI on iOS and macOS, React Native.
- **Local-first systems:** SQLite, background jobs, explicit permissions.

## Experience and recognition

- **NASA Psyche Mission × Arizona State University** (2025–2026): rebuilt the Raspberry Pi control systems behind a full-scale spacecraft exhibit and modelled its instruments in Blender. Capstone team project.
- **Honeywell Urban Air Mobility Hackathon:** led a team building C++ air-traffic routing with Dijkstra's algorithm. Won Best Innovation & Technology and $1,000.
- **Visionary Hands:** led a five-person team on a glove that reads American Sign Language and speaks it aloud (ESP32, C++).

## Contact

[Portfolio](https://www.bharath-gowda.com) · [LinkedIn](https://www.linkedin.com/in/bharath-shivashankar-gowda/) · [Email](mailto:bharath.gowda.cs26@gmail.com)
