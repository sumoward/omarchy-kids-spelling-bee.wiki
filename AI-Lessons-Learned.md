# AI & Agent Lessons Learned (Kids Spelling Bee)

This page records what we learned about working with AI and autonomous coding agents while building **Kids Phonics & Weekly Spelling Bee** (`sumoward/omarchy-kids-spelling-bee`).

## How AI & Agents Interacted with Rust, Phonics & Offline TTS

- **Deterministic domain engines shine with AI agents:** Pure Rust modules for SM-2 spaced repetition (`srs.rs`), mistake-pattern diagnostics (`ie/ei` swaps, silent `e`, digraphs, vowel teams, transpositions), and the 4-level phonics hint ladder (`phonics.rs`) are straightforward for agents to reason about and exhaustively unit test.
- **Abstracting offline TTS keeps CI portable:** Wrapping `piper`, `espeak-ng`, `spd-say`, and prerecorded audio behind `tts.rs` allowed agents to test fallback selection and command construction without requiring audio hardware or installed voice models on the build machine.
- **Shared patterns across sibling plugins compound velocity:** Reusing the Rust + QML stdin/stdout JSON-lines architecture and Argon2id parent-PIN model from `omarchy-kids-routine-board` reduced design ambiguity and security drift.

## Verification Boundaries

- **Audio quality and kid-facing pacing require human ear testing:** Automated tests verify that phonics chunks, SRS intervals, and TTS invocations behave as specified, but speech clarity, speaking speed, and fullscreen `Overlay.qml` keyboard flow must be tried aloud on a real Linux desktop.
- **Word-list import edge cases:** Parents paste weekly school lists in messy formats (numbered, comma-separated, `word | sentence`, JSON) — writing parser tests for every noisy input format prevented brittle failures.

## Practical Takeaways

- **Keep domain heuristics pure and table-driven:** Phonics rules and mistake classifiers are easiest for agents to refine when backed by explicit test tables of word/attempt pairs.
- **Design for zero-cloud graceful degradation:** Supporting multiple local TTS engines with clean fallback order avoids locking the plugin to a single Linux distribution setup.
- **Reuse proven security primitives across projects:** Standardizing Argon2id + stdin-only PIN transport across sibling plugins prevents subtle regressions.
