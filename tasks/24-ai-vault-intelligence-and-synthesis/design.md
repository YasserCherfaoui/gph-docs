# 24 — AI Vault Intelligence, RAG & Synthesis: Design

- **Modules:** `gph_core::ai::rag`, `gph_core::ai::embeddings`, `gph_core::ai::synthesis`

## Sidecar Vector Store (`.gph/vectors.db`)

```sql
CREATE TABLE IF NOT EXISTS chunks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    note_path TEXT NOT NULL,
    heading TEXT,
    content_hash TEXT NOT NULL,
    model TEXT NOT NULL,
    vector BLOB NOT NULL
);
```

- Splitting notes on `##` headings keeps retrieval sharply scoped and preserves exact heading anchors for citations.
- Deleting `.gph/vectors.db` never touches `.md` notes or `.gph/index.db`.

## Hybrid Scoring

- Combine normalized FTS5 BM25 score with cosine similarity over chunk vectors (configurable weight), falling back cleanly to FTS5-only when embeddings are disabled.
- Display exact source notes sent to the provider inside the Ask/Digest UI.
