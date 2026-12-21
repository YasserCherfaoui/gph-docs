# 05 — TUI Viewer and Editor: Requirements

- **Phase:** 1
- **Repository:** `gph`

## Functional Requirements

1. Bare `gph` launches an interactive terminal UI built with `ratatui` and `crossterm`.
2. Layout includes:
   - File tree / note list sidebar on the left.
   - Markdown viewer / built-in text editor on the right.
   - Backlinks panel for the active note.
   - Instant search popup triggered by `/`.
3. Keyboard shortcuts:
   - `q` — Quit (when not in edit/search input mode).
   - `/` — Open instant search popup.
   - `e` — Toggle edit mode for the active note (`Ctrl+S` to save, `Esc` to exit edit mode).
   - `n` — Create a new note via prompt.
   - `d` — Open or create today's daily note.
   - Arrow keys / `j`/`k` — Navigate note list and scroll viewer.
   - `Enter` — Open selected note or search result.
4. Restore terminal state cleanly on exit or panic.
