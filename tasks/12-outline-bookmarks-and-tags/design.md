# 12 — Outline, Bookmarks & Nested Tags: Design

- **Modules:** `crates/gph-core/src/{outline,bookmarks,tags}.rs`

## Architecture

- `extract_headings(markdown) -> Vec<HeadingItem { level, text, line }>` shared by `gph-gui`, `gph-gpui`, and `gph` TUI.
- `Bookmarks` stored cleanly under `.gph/bookmarks.toml` without touching user `.md` files.
- Tag tree builder splits tags on `/` into a deterministic `BTreeMap` tree with cumulative counts.
- `Vault::rename_tag(old_tag, new_tag)` reuses the same code-block-aware text scanner as link refactoring.
