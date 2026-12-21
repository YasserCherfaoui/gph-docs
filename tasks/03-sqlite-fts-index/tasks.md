# 03 — SQLite FTS Index: Tasks

- [ ] Implement SQLite schema initialization with `rusqlite` bundled + FTS5.
- [ ] Implement incremental `sync(&Vault)` inside a transaction.
- [ ] Implement link target resolution pass (`target_raw` -> `target_path`).
- [ ] Implement `search(query, limit)` returning ranked snippets.
- [ ] Implement `list_tags()` and `get_links(note)` (outlinks + backlinks).
- [ ] Implement `export_json()` data structures with `serde`.
- [ ] Add integration tests verifying incremental re-indexing, deletion, FTS search, tags, and backlinks.
