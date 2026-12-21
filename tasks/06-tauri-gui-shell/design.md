# 06 — Tauri GUI Shell: Design

- **Backend:** `src-tauri/` wrapping `gph-core` in managed `Mutex<AppContext>` state.
- **Frontend:** `src/` React + TypeScript + Vite.

## IPC Commands

- `open_vault(path)` / `init_vault(path)`
- `list_notes()`
- `read_note(path)` / `save_note(path, content)` / `create_note(title)`
- `open_daily_note()`
- `search_notes(query, limit)`
- `get_links(path)`
- `list_tags()`

## Layout

- Left sidebar: vault selector, daily note button, search bar, file tree, tag list.
- Main pane: active note editor (feature `07`).
- Right collapsible panel: backlinks and outgoing links.
