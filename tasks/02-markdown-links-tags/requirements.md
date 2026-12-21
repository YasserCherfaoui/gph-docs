# 02 — Markdown, Links & Tags: Requirements

- **Phase:** 1
- **Repository:** `gph` (`gph-core`)

## Functional Requirements

1. Parse optional YAML frontmatter (`--- ... ---`) at the top of a `.md` file to extract `title`, `tags`, and arbitrary string metadata without mutating the file.
2. Parse Markdown content using `pulldown-cmark` so links and tags inside fenced code blocks or inline code spans are ignored.
3. Extract `[[wiki-links]]`, supporting:
   - Basic links: `[[Note Title]]`
   - Aliased links: `[[Note Title|Display Text]]`
   - Heading/block links: `[[Note Title#Section]]`
   - Relative path links: `[[folder/note]]`
4. Extract inline `#tags` (supporting nested tags like `#work/project-a` and Unicode word characters).
5. Resolve outgoing links to vault notes (case-insensitive stem/title/relative-path matching) and expose unresolved links.
6. Derive a note title using fallback order: frontmatter `title` -> first H1 heading -> filename stem.
