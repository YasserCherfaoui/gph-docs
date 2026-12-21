# ADR 002: Shared `gph-core` Rust Library Across All Interfaces

- **Status:** Accepted
- **Date:** 2026-12-21

## Context

Graphene will ship three distinct user interfaces across separate repositories: a CLI/TUI binary (`gph`), a Tauri v2 desktop app (`gph-gui`), and a pure-Rust GPUI desktop app (`gph-gpui`). Duplicating vault discovery, Markdown link/tag parsing, daily note naming, or SQLite schema logic across three repos would cause drift, subtle bugs, and incompatible indexes.

## Decision

Extract all domain logic into a single Rust library crate named **`gph-core`**, housed in the `gph` repository alongside the `gph` CLI/TUI binary crate.

`gph-core` owns:
- Vault discovery, initialization, and `.gph/config.toml` loading.
- Directory walking and note CRUD operations (respecting ignored folders).
- YAML frontmatter parsing, inline `#tag` extraction, and `[[wiki-link]]` parsing (via `pulldown-cmark` + targeted link scanning).
- Daily note path resolution and creation.
- SQLite index schema, incremental sync, FTS5 search, tag aggregation, and backlink/outlink resolution.
- JSON export data structures (`serde`).

Consumers (`gph-gui` and `gph-gpui`) depend on `gph-core` via Cargo (path dependency during local sibling development or git dependency for standalone builds).

## Consequences

- **Positive:** Single source of truth for vault semantics, index schema, and serialization. Bug fixes and performance improvements benefit all three interfaces immediately.
- **Negative:** Breaking changes to `gph-core`'s public API require coordinated updates in downstream GUI repos.
- **Mitigation:** Keep `gph-core`'s public API small, well-typed, and decoupled from terminal/UI crates (`ratatui`, `crossterm`, `clap`, `tauri`, `gpui`).
