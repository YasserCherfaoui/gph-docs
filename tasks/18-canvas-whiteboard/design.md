# 18 — Canvas Infinite Whiteboard: Design

- **Modules:** `crates/gph-core/src/canvas.rs`, `gph-gui`, `gph-gpui`

## Architecture

- Implement serde-backed JSON Canvas v1.0 structs (`CanvasFile`, `CanvasNode`, `CanvasEdge`) inside `gph-core::canvas` with unknown-field preservation.
- Index `.canvas` files in `Vault::scan()` alongside `.md` files so they appear in the sidebar and Quick Switcher.
- Reuse pan/zoom interaction model from the Mermaid viewer in `gph-gpui` and HTML5/SVG canvas in `gph-gui`.
