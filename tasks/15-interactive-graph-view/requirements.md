# 15 — Interactive Graph View: Requirements

- **Phase:** 5 (Visual & Spatial Knowledge)
- **Repository:** `gph-core`, `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Global Graph View:** Interactive force-directed network of all notes (nodes) and `[[wiki-links]]` (edges) in the vault.
2. **Local Graph View:** Focused neighborhood graph (configurable depth `1–3`) centered on the currently open note.
3. **Interaction:** Pan, zoom, hover highlight (showing connected neighbors), drag nodes, and click any node to open it.
4. **Filtering:** Filter by tag, folder path, search query, and toggle orphan nodes (notes with zero links).
5. **CLI Export:** `gph export --graph` outputs nodes/edges JSON for external tools.
