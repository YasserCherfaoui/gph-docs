# 03 — SQLite FTS Index: Requirements

- **Phase:** 1
- **Repository:** `gph` (`gph-core`)

## Functional Requirements

1. Store the derived index in `<vault>/.gph/index.db` using `rusqlite` with bundled SQLite and FTS5 enabled.
2. Sync the index incrementally on open/refresh:
   - Insert new `.md` files.
   - Re-index modified files (detected by `size_bytes` or `modified_unix`).
   - Delete records for files removed from disk.
3. Provide fast full-text search returning ranked results with note path, title, and snippet.
4. Provide tag listing with note counts (`tags() -> Vec<TagCount>`).
5. Provide outgoing link and incoming backlink queries for any note (`links(note) -> NoteLinks`).
6. Provide structured JSON export (`export_vault()`) containing notes, tags, links, and metadata.
7. Recover cleanly if `.gph/index.db` is missing or deleted.
