# 05 — TUI Viewer and Editor: Tasks

- [ ] Implement terminal setup/teardown guard with `crossterm`.
- [ ] Implement `AppState` and mode transitions (`Normal`, `Edit`, `Search`, `NewNote`).
- [ ] Render layout: left note tree, right Markdown viewer/editor, backlinks panel, status bar.
- [ ] Implement instant search popup (`/`) backed by `gph-core` FTS5.
- [ ] Implement built-in line editor (`e`, `Ctrl+S`, `Esc`) syncing index on save.
- [ ] Implement `n` (new note) and `d` (daily note) actions.
- [ ] Smoke-test TUI initialization and rendering.
