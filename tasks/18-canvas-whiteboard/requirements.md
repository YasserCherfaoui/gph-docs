# 18 — Canvas Infinite Whiteboard: Requirements

- **Phase:** 6 (Visual & Spatial Knowledge)
- **Repository:** `gph-core`, `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Open `.canvas` Format Compatibility:** Read and write Obsidian's open JSON Canvas v1.0 specification (`.canvas` files) so boards open seamlessly in both Graphene and Obsidian.
2. **Card Types:** Support text cards (Markdown), file cards (embedded vault notes), link cards (URLs), image cards, and group containers.
3. **Edges & Arrows:** Connect cards with labeled directional edges and selectable anchor sides (`top`, `right`, `bottom`, `left`).
4. **Infinite Pan & Zoom:** Smooth 2D canvas panning, zoom-to-cursor, grid snapping, and box-selection / drag-repositioning.
