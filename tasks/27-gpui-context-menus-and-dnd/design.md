# Design — Tab/Folder Context Menus & In-App Drag-and-Drop (`gph-gpui`)

- Extend `ContextMenuTarget` with `Tab(String)` and `Folder(String)` variants in `src/app.rs` and render their actions in `src/modals/context_menu.rs`.
- Use GPUI's typed `on_drag` / `on_drop` with small payload structs `DraggedNote(String)` and `DraggedTab(usize)`.
- Moving a note onto a folder calls `rename_note_with_links` and updates `open_tabs`, `active_path`, and `bookmarks`.
- Reordering tabs swaps indices in `self.open_tabs` and calls `save_workspace_state()`.
