# 12 — Outline, Bookmarks & Nested Tags: Requirements

- **Phase:** 4 (Obsidian Parity)
- **Repository:** `gph-core`, `gph`, `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Outline / Table of Contents:** Live collapsible heading hierarchy (`H1`–`H6`) for the active note with click-to-jump scrolling.
2. **Bookmarks / Favorites:** Users can pin notes and starred search queries persisted in `.gph/bookmarks.toml` (or `.json`).
3. **Nested Tags:** Support hierarchical tags such as `#project/graphene/ui` rendered as an expandable tag tree in the sidebar.
4. **Bulk Tag Rename:** Rename `#old-tag` (and nested children) across the vault safely, skipping code blocks.
