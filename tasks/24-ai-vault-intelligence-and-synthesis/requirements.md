# 24 — AI Vault Intelligence, RAG & Synthesis: Requirements

- **Phase:** 5 (AI Integration)
- **Repository:** `gph` (`gph-core`), `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Ask Your Vault (FTS5-Grounded RAG):** Retrieve top matching notes via existing SQLite FTS5 (`Index::search`), stream synthesized answers, and cite notes using **clickable `[[wiki-links]]`**.
2. **Hybrid Semantic Search (Optional Sidecar):** Support chunk-level embeddings (split by `##` headings) stored as `f32`/`i8` `BLOB`s in a separate `.gph/vectors.db` sidecar, blending cosine similarity with FTS5 BM25 (keeping core `.gph/index.db` untouched and zero native C dependencies).
3. **Vault-Aware Auto-Linking & Tag Hygiene:** Suggest missing `[[wiki-links]]` to existing vault notes and recommend `#tags` preferring existing tags from `index.list_tags()` to avoid tag sprawl.
4. **Frontmatter Enrichment:** Opt-in generation/update of YAML `title`, `tags`, and one-line `summary`.
5. **Orphan & Cluster Discovery:** Identify unlinked notes that belong together and propose a "Map of Content" (MOC) note.
6. **Synthesis & Review:**
   - Periodic digests from `daily/*.md` (weekly/monthly summary + unfinished `- [ ]` tasks).
   - Multi-note briefs with backlinks to every source note.
   - Study artifacts (TL;DR callouts, key takeaways, Q/A flashcards).
   - Meeting/project action-item extractor (`- [ ]`, owners, deadlines).
7. **Custom Prompt Templates & Batch Triage:** Support reusable prompt files in `.gph/prompts/*.md` (invocable from CLI and command palette) plus optional `inbox/` triage proposals.
8. Provide CLI commands: `gph ask "<q>"`, `gph links-suggest <note>`, `gph digest [--days 7]`, and stdin/stdout piping.
