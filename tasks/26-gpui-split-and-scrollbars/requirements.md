# Requirements — Center Split Resize & Scrollbars (`gph-gpui`)

## Problem
The left sidebar and right panel are resizable, but the center Editor ↔ Preview split is fixed at 50/50. Only the Editor pane currently shows a `scrollbar_overlay` indicator, and scrollbar thumbs cannot be dragged.

## Requirements
1. Add a draggable `4px` divider between Editor and Preview in `ViewMode::Split`, clamped to `0.25..=0.75` and persisted as `split_ratio` in `.gph/workspace.json`.
2. Attach `scrollbar_overlay` to the Preview pane, Left Sidebar, and Right Panel using dedicated `ScrollHandle`s.
3. Make scrollbar thumbs draggable for fast jumping through long notes and lists.
4. Keep `embed_max_w` synchronized with the live `split_ratio`.
