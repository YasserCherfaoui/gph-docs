# 19 — Export, Structured Queries, Plugins & Sync: Design

- **Modules:** `crates/gph-core/src/{export,query}.rs`, ADR follow-ups in `gph-docs/adrs/`

## Architecture

- HTML export uses `pulldown-cmark` + `syntect` + `gph-mermaid::render_svg_themed` to produce self-contained offline HTML files with zero JS dependencies.
- Query engine translates a small, safe DSL (`FROM #tag WHERE status = "open" SORT modified DESC`) into parameterized SQLite queries against `.gph/index.db`.
- Plugin ADR will compare `mlua` (Lua 5.4), `wasmtime`/`wasmi`, and CLI-hook extensions before implementation.
