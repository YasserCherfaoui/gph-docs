# 11 — Rich Markdown Blocks: Design

- **Modules:** `gph-gui/src/components/Preview.tsx`, `gph-gpui/src/preview.rs`, `gph/src/tui.rs`

## Architecture

- Enable `Options::ENABLE_TABLES`, `Options::ENABLE_FOOTNOTES`, and `Options::ENABLE_TASKLISTS` in `pulldown-cmark` across `gph-gpui` and `gph`.
- Add `PreviewBlock::{Table, Callout, MathBlock, FootnoteDef}` to `gph-gpui/src/preview.rs` with source line numbers attached to `TaskItem` so clicking toggles the exact line in `EditorBuffer`.
- In `gph-gui`, integrate `remark-gfm`, callout transforms, and `katex` (or lazy-loaded math renderer to keep bundle size small).
