# 17 — Live Preview & Native BiDi / IME: Design

- **Modules:** `gph-gpui/src/{editor,input}.rs`, `gph-gui/src/components/Editor.tsx`

## Architecture

- In `gph-gpui`, implement GPUI's `EntityInputHandler` / `ElementInputHandler` backed by `EditorBuffer` to enable native OS IME, emoji picker, and accurate shaped-text cursor hit-testing (`window.text_system().shape_line(...)`).
- Replacing estimated monospace `0.60 * font_size` column math with shaped-line glyph positions automatically fixes proportional fonts, emoji widths, and mixed Arabic/English clicks.
- Add `ViewMode::LivePreview` hiding syntax delimiters on non-active lines.
