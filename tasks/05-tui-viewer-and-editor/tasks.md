# 05 — TUI Viewer and Editor: Tasks

- [x] Implement terminal setup/teardown guard with `crossterm`.
- [x] Implement `AppState` and mode transitions (`Normal`, `Edit`, `Search`, `NewNote`).
- [x] Render layout: left note tree, right Markdown viewer/editor, backlinks panel, status bar.
- [x] Implement instant search popup (`/`) backed by `gph-core` FTS5.
- [x] Implement built-in line editor (`e`, `Ctrl+S`, `Esc`) syncing index on save.
- [x] Implement `n` (new note) and `d` (daily note) actions.
- [x] Smoke-test TUI initialization and rendering.
