# 03 — SQLite FTS Index: Design

- **Module:** `gph_core::index`

## Schema

```sql
CREATE TABLE IF NOT EXISTS notes (
    path TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    body TEXT NOT NULL,
    size_bytes INTEGER NOT NULL,
    modified_unix INTEGER NOT NULL
);

CREATE VIRTUAL TABLE IF NOT EXISTS notes_fts USING fts5(
    path UNINDEXED,
    title,
    body,
    content='notes',
    content_rowid='rowid'
);

CREATE TABLE IF NOT EXISTS tags (
    note_path TEXT NOT NULL REFERENCES notes(path) ON DELETE CASCADE,
    tag TEXT NOT NULL,
    PRIMARY KEY (note_path, tag)
);

CREATE TABLE IF NOT EXISTS links (
    source_path TEXT NOT NULL REFERENCES notes(path) ON DELETE CASCADE,
    target_raw TEXT NOT NULL,
    target_path TEXT
);
```

## Sync & Resolution

- Wrap incremental sync inside a single SQLite transaction.
- Maintain `notes_fts` cleanly on insert/update/delete.
- Resolve `links.target_path` in a post-sync pass against the full set of indexed note paths and titles (so creation order never breaks backlinks).
- Enable `PRAGMA foreign_keys = ON;`.
