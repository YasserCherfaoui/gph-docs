# Design — Selectable & Copyable Preview Text (`gph-gpui`)

- Introduce a lightweight `PreviewSelection { block_idx, anchor_col, cursor_col }` (or multi-block range) on `GrapheneApp`.
- Add a read-only `SelectableTextElement` (sharing `shape_text` / `paint_char_range_quads` helpers with `src/editor_element.rs`) for rendered preview blocks.
- Keep `Copy` (`Cmd/Ctrl+C`) working when `focus_area == FocusArea::Preview`.
- Add a `Copy` button on every fenced code block header in Preview mode for instant one-click copying.
