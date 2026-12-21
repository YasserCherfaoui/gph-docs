# 17 — Live Preview & Native BiDi / IME: Requirements

- **Phase:** 5 (Editor Excellence)
- **Repository:** `gph-gpui`, `gph-gui`

## Functional Requirements

1. **Inline Live Preview Mode:** Third editor mode alongside Edit and Split where headings, bold/italic, links, callouts, images, and Mermaid blocks render inline — expanding raw Markdown syntax only on the active line containing the cursor.
2. **Native BiDi & Arabic/RTL Cursor Handling (`gph-gpui`):** Proper visual ordering and cursor movement for mixed Arabic/English lines (`RTL` + `LTR` runs) matching `gph-gui`.
3. **OS IME Composition (`gph-gpui`):** Support native macOS/Linux/Windows dead-keys, accents, CJK, Arabic, and emoji picker composition events (`EntityInputHandler`).
4. **Syntax-Colored Editor Lines:** Optional subtle token highlighting inside raw Markdown/code blocks while typing.
