# Eetu

Building a small self-hosted universe on a Raspberry Pi and a Mac mini.
Solo island by design — everything here is working software for an audience
of one household, published because there's no reason not to.

**Current orbit**

- [halo](https://github.com/eetu/halo) — home control center (Hue, PV forecast, dashboard)
- [chat](https://github.com/eetu/chat) — LLM chat UI for the LAN, backed by Ollama/ComfyUI/Whisper/Piper
- [scribe](https://github.com/eetu/scribe) — Audible library mirror → M4B → audiobookshelf
- [ocular](https://github.com/eetu/ocular) — Pi camera vision; currently counts the cat's exercise-wheel revolutions
- [raspi](https://github.com/eetu/raspi) / [mini](https://github.com/eetu/mini) — pyinfra IaC that builds the whole fleet from a blank OS image

**Shared bones:** Rust (axum) backends, Svelte/React SPAs, one design language
across the family, a house [eslint-config](https://github.com/eetu/eslint-config),
and [claude-skills](https://github.com/eetu/claude-skills) that teach the patterns
to the robot.

Stars not expected. Issues welcome anyway.
