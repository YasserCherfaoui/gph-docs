# 13 — Templates & Properties Editor: Requirements

- **Phase:** 4 (Obsidian Parity)
- **Repository:** `gph-core`, `gph`, `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Templates Folder:** Support reusable Markdown templates stored in a configurable vault folder (default: `templates/`).
2. **Template Variables:** Expand `{{title}}`, `{{date}}`, `{{date:FORMAT}}`, `{{time}}`, and `{{cursor}}` when inserting a template or creating a new/daily note.
3. **Daily Note Template:** Optional template configured in `.gph/config.toml` automatically applied when running `gph daily` or clicking Daily Note.
4. **Structured Properties Editor:** Replace the read-only frontmatter bar with an editable key-value UI supporting text, list/tags, number, date, and boolean values while writing valid YAML frontmatter back to the `.md` file.
