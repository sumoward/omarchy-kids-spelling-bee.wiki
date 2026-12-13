# Kids Phonics & Weekly Spelling Bee — Wiki

Welcome to the documentation Wiki for **Kids Spelling Bee** (`io.github.sumoward.kids-spelling-bee`), an offline, Rust-backed **Omarchy Quattro** shell plugin for kids' spoken phonics and weekly school spelling practice.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — zero cloud calls, offline speech synthesis, spaced repetition, and parent-managed word lists.

> **Branch note:** The full plugin codebase lives on the `main` branch of this repository (while `master` currently holds only the initial `README.md`).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Rust/Cargo build prerequisites, optional offline TTS engines (`espeak-ng`, `piper`, `spd-say`), and `./build.sh` installation
- **[Architecture](Architecture)** — QML UI (`BarWidget.qml`, `Panel.qml`, `Overlay.qml`), Rust backend modules (`rust/src/`), and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Fullscreen keyboard shortcuts, Omarchy IPC commands, importing weekly word lists, Argon2id parent PIN, and local storage

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Testing offline phonics/SRS engines in Rust, abstracting local TTS backends, and QML overlay ergonomics

## What Was Explored Here

- Combining a Rust SM-2-style spaced-repetition scheduler (`srs.rs`) with mistake-pattern diagnostics (`ie/ei` swaps, missing silent `e`, double letters, digraphs, vowel teams, transpositions)
- Generating a 4-level progressive phonics hint ladder (`phonics.rs`) with syllable splits and phoneme chunk chips (`sh`, `igh`, `tion`, `ea`, silent `e`)
- Speaking words and example sentences completely offline via `piper`, `espeak-ng`, `spd-say`, or prerecorded audio (`tts.rs`)