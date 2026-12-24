# Tasks — Center Split Resize & Scrollbars (`gph-gpui`)

- [ ] Add `ResizeDrag::Center` and persisted `split_ratio` (`0.25..=0.75`) in `.gph/workspace.json`.
- [ ] Update `embed_max_w` calculation to use live `split_ratio`.
- [ ] Add `ScrollHandle` + `scrollbar_overlay` to Preview pane, Left Sidebar, and Right Panel.
- [ ] Support click-and-drag thumb scrolling via `ScrollHandle::set_offset`.
- [ ] Verify `cargo check --locked`, `cargo test --quiet`, and `cargo build --release --locked` with 0 warnings.
