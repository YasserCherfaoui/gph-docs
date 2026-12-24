# Design — Center Split Resize & Scrollbars (`gph-gpui`)

- Extend `ResizeDrag` enum in `src/app.rs` with `Center`.
- Store `split_ratio: f32` (default `0.5`) on `GrapheneApp`; serialize/parse in `workspace.json`.
- Replace `.flex_1()` on Split panes with explicit computed widths from `(center_w - 4.0) * split_ratio` and remainder.
- Add `preview_scroll`, `sidebar_scroll`, and `links_scroll` `ScrollHandle`s and mount `scrollbar_overlay` in a `relative()` wrapper around each scroll view.
- Add optional `ScrollDragState` so dragging a scrollbar thumb maps pointer Y directly to `ScrollHandle::set_offset`.
