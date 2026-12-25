# 21 — AI Proofreading, Writing & Translation: Requirements

- **Phase:** 5 (AI Integration)
- **Repository:** `gph` (`gph-core`), `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Structured Proofreading (Diff-First):** Check grammar, spelling, punctuation, clarity, and conciseness on selected text or the active note, returning per-change diffs (`original`, `replacement`, `reason`) with **Accept / Reject** controls. Never overwrite `.md` files silently.
2. **Tone & Style Rewrites:** Support quick rewrites (academic, concise, technical, friendly, executive) on selected text.
3. **Bilingual Translation (`EN ↔ AR`):** Translate while preserving Markdown syntax, fenced code blocks, YAML frontmatter, and `[[wiki-links]]` verbatim.
4. **Personal Style Guide / Glossary:** Automatically append optional `<vault>/.gph/style.md` (preferred spellings, domain terms, bilingual terminology pairs) to proofreading and translation prompts.
5. **Messy Input → Clean Markdown:** Convert brain dumps, rough bullets, or pasted transcripts into clean headings, lists, and `- [ ]` checklists.
6. Provide CLI access: `gph proofread <note> [--diff|--apply]` with stdin/stdout pipe support.
