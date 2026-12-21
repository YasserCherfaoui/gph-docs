# 02 — Markdown, Links & Tags: Design

- **Module:** `gph_core::parser`

## Key Types

- `Frontmatter`:
  - `title: Option<String>`
  - `tags: Vec<String>`
  - `raw: String`
- `WikiLink`:
  - `target: String` (raw target before `|` and `#`)
  - `heading: Option<String>`
  - `alias: Option<String>`
- `ParsedNote`:
  - `title: String`
  - `frontmatter: Option<Frontmatter>`
  - `tags: Vec<String>` (deduplicated, sorted, normalized without leading `#`)
  - `wiki_links: Vec<WikiLink>`
  - `body: String` (content after frontmatter for clean FTS indexing)

## Parsing Strategy

1. Split optional leading YAML frontmatter delimited by `---`.
2. Stream the Markdown body through `pulldown-cmark::Parser`.
3. Only inspect `Event::Text` segments outside `CodeBlock` and `Code` events for `[[...]]` and `#tag` tokens.
4. Capture the first top-level `# Heading` event as fallback title.
