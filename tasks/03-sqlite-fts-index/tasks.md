# 03 — SQLite FTS Index: Tasks

- [x] Implement SQLite schema initialization with `rusqlite` bundled + FTS5.
- [x] Implement incremental `sync(&Vault)` inside a transaction.
- [x] Implement link target resolution pass (`target_raw` -> `target_path`).
- [x] Implement `search(query, limit)` returning ranked snippets.
- [x] Implement `list_tags()` and `get_links(note)` (outlinks + backlinks).
- [x] Implement `export_json()` data structures with `serde`.
- [x] Add integration tests verifying incremental re-indexing, deletion, FTS search, tags, and backlinks.
