# 13 — Templates & Properties Editor: Design

- **Modules:** `crates/gph-core/src/{templates,frontmatter}.rs`

## Architecture

- Template engine uses zero-dependency string substitution for `{{title}}`, `{{date}}`, `{{time}}`, and custom strftime-lite tokens.
- Frontmatter serializer round-trips unknown YAML keys intact so Obsidian-authored properties are never stripped.
- Properties UI renders typed chips/inputs above the editor in both `gph-gui` and `gph-gpui`, with a quick `+ Add property` button.
