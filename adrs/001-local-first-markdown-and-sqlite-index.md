# ADR 001: Local-First Plain Markdown Storage and Rebuildable SQLite Index

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

Graphene (`gph`) aims to be a fast, Obsidian-compatible knowledge base that never locks users into a proprietary format. At the same time, instant full-text search, tag browsing, and backlink graphs become slow if every query rescans and re-parses hundreds or thousands of Markdown files on disk.

## Decision

1. **Source of truth:** Plain UTF-8 `.md` files inside a user-managed local vault folder. Graphene never alters note content solely to store index metadata.
2. **Derived index:** A bundled SQLite database (`rusqlite`, with FTS5 enabled) stored at `<vault>/.gph/index.db`.
3. **Config file:** Lightweight TOML configuration stored at `<vault>/.gph/config.toml` (e.g., daily notes folder, date format, ignored directories).
4. **Rebuildability:** Deleting `.gph/index.db` never loses user data; `gph-core` automatically detects missing or stale entries (via file path, size, and modification time / content hash) and rebuilds the index incrementally.

## Consequences

- **Positive:** 100% compatibility with Obsidian, Git workflows, and plain-text tools. Sub-millisecond FTS5 queries and backlink lookups. Zero external database installation required (SQLite is bundled).
- **Negative:** Slight disk overhead for `.gph/index.db` and the need to keep incremental sync logic accurate when external editors modify files.
- **Mitigation:** Include `.gph/index.db*` in the vault's default `.gitignore` guidance and support a full re-index command/method when needed.
