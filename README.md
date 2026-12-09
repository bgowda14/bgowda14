# Bharath Gowda

**Software Engineer · AI infrastructure and backend systems**

Tempe, Arizona · B.S. Computer Science, Arizona State University (2026) · Open to full-time roles

I build developer tools and backend systems for AI agents, with an emphasis on reliability: safe state handoff, failure recovery and explicit permissions.

## Selected work

### [CrossPoint](https://github.com/bgowda14/CrossPoint)

Move a Claude Code conversation to Codex and back, keeping context, attachments and unfinished work. Switches by hand or automatically at a confirmed usage limit. Public alpha, Apache-2.0.

- Explicit execution ownership, non-intrusive Git checkpoints, crash recovery and per-project consent, on local SQLite state.
- 75 automated tests in CI on macOS. Hooks add under 10 ms per action (median); live switches took 1.5–3.7 s.
- Automatic fallback is validated with simulated usage limits, not yet at genuine quota exhaustion.

`Swift` `SQLite` `macOS`

### [Astra](https://github.com/bgowda14/astra)

A voice-driven home assistant: SwiftUI iOS and macOS clients and a FastAPI server on a home Linux machine, with SQLite memory and smart-home control. Early prototype, Apache-2.0.

- 293 server tests pass, run in CI on every change. The Swift apps have no automated tests yet.

`Swift` `Python` `FastAPI` `SQLite`

### [Personal AI Phone Assistant](https://github.com/bgowda14/personal-ai-phone-assistant)

Screens calls on my own number. Twilio webhooks are signature-verified, callers are classified live with OpenAI structured outputs, and a rule engine transfers, takes a message or rejects. Calls still complete if the model or database fails. Deployed on AWS Lambda for personal use; no automated tests yet.

`Python` `FastAPI` `PostgreSQL` `Twilio` `React Native` `AWS Lambda`

## Experience and recognition

- **NASA Psyche Mission × Arizona State University** (2025–2026): Raspberry Pi control systems and Blender instrument models for a full-scale spacecraft exhibit, as part of the capstone team.
- **Honeywell Urban Air Mobility Hackathon:** led a team building C++ air-traffic routing with Dijkstra's algorithm. Best Innovation & Technology, $1,000.

## Contact

[Portfolio](https://www.bharath-gowda.com) · [LinkedIn](https://www.linkedin.com/in/bharath-shivashankar-gowda/) · [Email](mailto:bharath.gowda.cs26@gmail.com)
