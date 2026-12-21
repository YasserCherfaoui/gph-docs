# 07 — Tauri Rich-Text Editor: Requirements

- **Phase:** 2
- **Repository:** `gph-gui`

## Functional Requirements

1. Built-in rich-text Markdown editor (TipTap or CodeMirror 6 with live preview).
2. Saves **plain `.md` files** directly to disk via `gph-core` with no proprietary serialization.
3. Full support for:
   - `[[wiki-links]]` with click-to-navigate and note autocomplete/creation.
   - `#tags` highlighting and navigation.
   - Arabic / RTL bidirectional text (`dir="auto"` per block).
   - Native emoji rendering and input.
4. Debounced auto-save and explicit save shortcut (`Cmd/Ctrl+S`), keeping `.gph/index.db` in sync.
5. Unsaved-change indicator and clean handling when switching notes.
