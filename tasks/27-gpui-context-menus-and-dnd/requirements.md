# Requirements — Tab/Folder Context Menus & In-App Drag-and-Drop (`gph-gpui`)

## Problem
Sidebar notes and the editor pane have right-click context menus, but open tabs and folder headers do not. External image drops work, but users cannot drag notes between folders or reorder open tabs.

## Requirements
1. Right-click context menu on open tabs: `Close Tab`, `Close Other Tabs`, `Pin in Split`, `Reveal in Finder`.
2. Right-click context menu on folder headers: `New Note in Folder`, `Expand/Collapse`.
3. Drag-and-drop a sidebar note onto another folder header to move it via `gph_core::Vault::rename_note_with_links` (preserving `[[wiki-links]]`).
4. Drag-and-drop open tabs to reorder `open_tabs` and persist the new order in `.gph/workspace.json`.
