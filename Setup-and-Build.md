# Setup and Build

> **Branch note:** The full plugin codebase lives on the `main` branch (`master` currently holds only the initial `README.md`).

## Dependencies

### Build Dependencies
- **Rust & Cargo** (`rustc` / `cargo`, edition 2021) to compile the native backend (`omarchy-kids-spelling-bee-backend` in `rust/`)

### Optional Runtime Dependencies (Offline Speech)
The plugin works visually without audio, or you can install at least one local speech engine:
- `espeak-ng` (easiest, lightweight: `sudo pacman -S espeak-ng`)
- `piper` + a local `.onnx` voice model (neural offline TTS)
- `speech-dispatcher` (`spd-say`)
- For `piper` or prerecorded `.wav`/`.ogg`/`.flac` audio: `pw-play` (PipeWire), `paplay` (PulseAudio), or `aplay` (ALSA)

## Install & Build

```bash
omarchy plugin add https://github.com/sumoward/omarchy-kids-spelling-bee.git --enable
cd ~/.config/omarchy/plugins/io.github.sumoward.kids-spelling-bee
# If default master lacks build.sh, check out main: git checkout main
./build.sh
omarchy restart shell
```

## Update & Uninstall

```bash
# Update
omarchy plugin update io.github.sumoward.kids-spelling-bee
cd ~/.config/omarchy/plugins/io.github.sumoward.kids-spelling-bee
./build.sh
omarchy restart shell

# Uninstall plugin (and optionally delete progress/word lists)
omarchy plugin remove io.github.sumoward.kids-spelling-bee
rm -rf ~/.local/share/omarchy-kids-spelling-bee
```