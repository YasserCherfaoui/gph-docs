# 09 — GPUI Markdown Editor: Requirements

- **Phase:** 3
- **Repository:** `gph-gpui`

## Functional Requirements

1. Clean, fast built-in Markdown editor rendered natively in GPUI.
2. Reads and writes plain UTF-8 `.md` files directly via `gph-core`.
3. Supports basic editing operations: typing, selection/navigation, newline, backspace/delete, copy/paste, and `Cmd/Ctrl+S` save.
4. Supports scrolling for long notes and visual indication of unsaved changes.
5. Re-indexes the saved note in `.gph/index.db` so backlinks, tags, and search stay current immediately.
