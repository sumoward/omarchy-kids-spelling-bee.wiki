# Architecture

Kids Spelling Bee pairs three QML surfaces (`BarWidget.qml`, `Panel.qml`, `Overlay.qml`) with a compiled Rust backend (`rust/src/`) handling SM-2-style spaced repetition, phonics hint generation, word-list import, Argon2id parent PINs, and offline TTS dispatch.

## System Flow

```mermaid
flowchart TD
    BAR["BarWidget.qml (Streak & Daily Goal)"] --> PANEL["Panel.qml (Practice / Progress / Parents)"]
    BAR --> OVERLAY["Overlay.qml (Fullscreen Spelling Bee)"]
    PANEL --> PROTO["rust/src/protocol.rs (JSON-Lines Backend)"]
    OVERLAY --> PROTO
    PROTO --> SRS["srs.rs (SM-2 Scheduler & Mistake Patterns)"]
    PROTO --> PHON["phonics.rs (4-Level Hint Ladder)"]
    PROTO --> IMP["import.rs & starter_packs.rs (K–5 & Weekly Lists)"]
    PROTO --> PIN["pin.rs (Argon2id Parent PIN)"]
    PROTO --> TTS["tts.rs (piper / espeak-ng / spd-say + pw-play)"]
    PROTO --> STORE["storage.rs (~/.local/share/omarchy-kids-spelling-bee/state.json)"]
```

## Directory Breakdown (`main` branch)

| Path | Responsibility |
| --- | --- |
| `manifest.json` | Omarchy Quattro plugin manifest (`io.github.sumoward.kids-spelling-bee`, `bar-widget`, `showStreakInBar`, `dailyGoal`, `speechRate`) |
| `BarWidget.qml` | Bar widget showing today's practice streak and remaining daily goal |
| `Panel.qml`, `Overlay.qml` | Anchored Practice/Progress/Parents panel and distraction-free fullscreen Spelling Bee overlay |
| `build.sh` | Compiles the release Rust binary from `rust/` |
| `rust/Cargo.toml` | Rust crate `omarchy-kids-spelling-bee-backend` (`argon2`, `chrono`, `dirs`, `rand_core`, `serde`, `serde_json`, `thiserror`) |
| `rust/src/` | `main.rs`, `protocol.rs`, `model.rs`, `srs.rs`, `phonics.rs`, `import.rs`, `starter_packs.rs`, `pin.rs`, `tts.rs`, `storage.rs` |