# Tasks — Tab/Folder Context Menus & In-App Drag-and-Drop (`gph-gpui`)

- [x] Add `ContextMenuTarget::Tab(String)` menu actions (`Close`, `Close Others`, `Pin in Split`, `Reveal`).
- [x] Add `ContextMenuTarget::Folder(String)` menu actions (`New Note in Folder`, `Expand/Collapse`).
- [x] Implement `DraggedNote` drag-and-drop onto folder headers using `rename_note_with_links`.
- [x] Implement `DraggedTab` drag-and-drop tab reordering persisted in `workspace.json`.
- [x] Verify `cargo check --locked`, `cargo test --quiet`, and `cargo build --release --locked` with 0 warnings.
