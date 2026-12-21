# 09 — GPUI Markdown Editor: Design

- **Module:** `src/editor.rs`

## Editing Model

- Line-oriented or rope/buffer UTF-8 text model decoupled from rendering.
- Supports Unicode scalar/grapheme-safe cursor movement where feasible.
- Optional Markdown preview toggle using `pulldown-cmark` spans for headings, bold/italic, code, and links.
- Save handler writes plain `.md` via `gph-core::Vault::write_note` and refreshes `gph-core::Index`.
