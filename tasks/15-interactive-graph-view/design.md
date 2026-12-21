# 15 — Interactive Graph View: Design

- **Modules:** `crates/gph-core/src/graph.rs`, `gph-gui`, `gph-gpui`

## Architecture

- Shared pure-Rust force-directed layout engine in `gph-core::graph` (Fruchterman-Reingold / spring-repulsion simulation with deterministic seed and bounded iterations).
- Returns `GraphSnapshot { nodes: Vec<GraphNode>, edges: Vec<GraphEdge> }` sized and positioned cleanly.
- `gph-gpui` renders smoothly using SVG/canvas elements with pan/zoom (reusing the Mermaid modal interaction model).
- `gph-gui` renders on an HTML5 `<canvas>` for crisp 60fps interaction on 1,000+ node vaults.
