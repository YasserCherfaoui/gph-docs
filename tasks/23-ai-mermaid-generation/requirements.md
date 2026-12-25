# 23 — AI Mermaid Generation & Repair: Requirements

- **Phase:** 5 (AI Integration)
- **Repository:** `gph` (`gph-core`), `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Idea → Mermaid:** Turn a plain-language description (English or Arabic) into valid fenced ```` ```mermaid ```` syntax and insert it into the active note.
2. **Target-Aware Dialect:**
   - When targeting **`gph-gpui`**, constrain output to `flowchart` / `graph` (`TD`/`LR`/`TB`/`RL`) so it renders natively with the pure-Rust renderer.
   - When targeting **`gph-gui`**, allow the full Mermaid suite (sequence, ER, state, Gantt, architecture, C4, etc.).
3. **Self-Healing Validation Loop:** Validate generated Mermaid against `parse_flowchart()` (in `gph-gpui`) or `mermaid.render()` (in `gph-gui`); if parsing fails, automatically send the error back once to the provider to repair syntax before presenting it.
4. **Note → Visual Overview:** Generate a summary diagram from a long note or selected section.
5. **Diagram → Prose:** Explain an existing Mermaid block as clear bullet points.
6. Provide CLI command: `gph mermaid "<idea>" [--dialect flowchart|full]`.
