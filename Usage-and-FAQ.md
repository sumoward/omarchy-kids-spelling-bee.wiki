# Usage and FAQ

## Controls, Shortcuts & IPC

- **Bar widget:** Left-click to open the Practice / Progress / Parents panel; right-click (or click **Fullscreen**) for the fullscreen Spelling Bee overlay.
- **Fullscreen overlay shortcuts:**
  - `Enter` — Check spelling / advance to next word
  - `Ctrl+R` — Replay word audio
  - `Ctrl+S` — Speak word slowly
  - `Ctrl+H` — Next progressive phonics hint (levels 1–4)
  - `Esc` — Close overlay
- **Omarchy IPC:**
  ```bash
  omarchy-shell ipc call io.github.sumoward.kids-spelling-bee toggle
  omarchy-shell ipc call io.github.sumoward.kids-spelling-bee overlay
  ```

## Importing Weekly School Word Lists

In the **Parents** tab, paste plain text (`word | example sentence`, numbered lines, or comma-separated words) or JSON (`name`, `grade_level`, `words`), or practice with the built-in Kindergarten through Grade 5 starter packs.

## Privacy & Parent PIN

- **100% offline:** Speech synthesis, spaced repetition, and mistake pattern detection (`ie/ei` swaps, silent `e`, double letters, digraphs, vowel teams, transpositions) run locally.
- **Parent PIN:** Optional Argon2id-hashed PIN with lockout cooldown, sent strictly via stdin JSON-lines (never CLI args).
- **Local data:** Stored at `~/.local/share/omarchy-kids-spelling-bee/state.json`.