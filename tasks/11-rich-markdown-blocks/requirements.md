# 11 — Rich Markdown Blocks: Requirements

- **Phase:** 4 (Obsidian Parity)
- **Repository:** `gph-core`, `gph`, `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Tables:** Render GitHub-Flavored Markdown tables with header alignment and borders across preview panes (and clean column alignment in TUI).
2. **Callouts / Admonitions:** Render Obsidian-style `> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`, `> [!IMPORTANT]`, and `> [!CAUTION]` blocks with distinct icons/accents and optional titles.
3. **Interactive Task Lists:** Render `- [ ]` / `- [x]` checkboxes in preview; clicking a checkbox toggles the corresponding line in the underlying `.md` file and saves immediately.
4. **LaTeX Math:** Support inline (`$...$`) and display (`$$...$$`) math blocks (`katex` in `gph-gui`, clean SVG/typographic fallback in `gph-gpui`).
5. **Footnotes:** Parse and render `[^id]` references and footnote definitions with clickable jump links.
