# 10 — Link Refactoring, Unlinked Mentions & Anchors: Requirements

- **Phase:** 4 (Obsidian Parity)
- **Repository:** `gph` (`gph-core`), `gph-gui`, `gph-gpui`

## Functional Requirements

1. Renaming or moving a note automatically rewrites every matching `[[old-title]]`, `[[old/path]]`, and `[[old-title|alias]]` link across the vault without corrupting other text.
2. Unlinked mentions scanner detects plain-text occurrences of the active note's title or aliases that are not already inside `[[...]]`, code blocks, or frontmatter.
3. One-click action converts an unlinked mention into a `[[wiki-link]]` and updates `.gph/index.db`.
4. Support heading anchors (`[[note#Heading]]`) and block IDs (`[[note#^block-id]]`) for parsing, navigation, and backlink resolution.
5. Dry-run preview mode in CLI (`gph mv --dry-run`) showing affected files and line counts before rewriting links.
