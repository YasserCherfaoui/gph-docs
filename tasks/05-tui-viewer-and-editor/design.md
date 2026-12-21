# 05 — TUI Viewer and Editor: Design

- **Module:** `src/tui.rs`

## State Model

- `Mode`: `Normal`, `Edit`, `Search`, `NewNote`.
- `AppState`:
  - `vault: Vault`
  - `index: Index`
  - `notes: Vec<NoteSummary>`
  - `selected: usize`
  - `active_path: Option<String>`
  - `editor_lines: Vec<String>` + cursor `(row, col)`
  - `backlinks: Vec<LinkItem>`
  - `search_query: String` + `search_results: Vec<SearchHit>`
  - `status_message: String`

## Terminal Safety

- Enable raw mode + alternate screen on entry.
- Restore terminal via a drop guard / cleanup helper on normal exit and error paths.
