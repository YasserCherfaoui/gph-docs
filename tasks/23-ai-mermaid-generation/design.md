# 23 — AI Mermaid Generation & Repair: Design

- **Module:** `gph_core::ai::mermaid`

## Flow

1. User enters an idea (or selects a note section / existing Mermaid block).
2. Prompt specifies `MermaidDialect::FlowchartOnly` (`gph-gpui`) or `MermaidDialect::Full` (`gph-gui`).
3. Extract clean fenced Mermaid body (stripping accidental prose).
4. Validate locally (`mermaid::parse_flowchart` in `gph-gpui`, `mermaid.render` in `gph-gui`).
5. On error, issue at most one repair request containing the original snippet + exact parser error.
6. Render live preview with **Insert into Note** button.
