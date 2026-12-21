# gph-docs — Graphene Specification Book

Specifications, Architecture Decision Records (ADRs), and phased task breakdowns for **`gph` (Graphene)** — a lightweight, local-first, cross-platform Markdown knowledge base and Obsidian alternative.

## Polyrepo Map

| Repository | Purpose | Phase |
| --- | --- | --- |
| [`gph-docs`](https://github.com/YasserCherfaoui/gph-docs) | Specs book, ADRs (`001`–`004`), and feature task plans | Phase 0 (active) |
| [`gph`](https://github.com/YasserCherfaoui/gph) | Shared Rust core (`gph-core`) + standalone `gph` CLI/TUI binary | Phase 1 |
| `gph-gui` *(created in Phase 2)* | Standalone Tauri v2 + React/Vite/TypeScript desktop app with rich-text editor | Phase 2 |
| `gph-gpui` *(created in Phase 3)* | Standalone pure-Rust, zero-WebView GPU-accelerated desktop app (`zed-industries/gpui`) | Phase 3 |

## Directory Structure

- [`specs/overview.md`](specs/overview.md) — High-level product vision, vault compatibility contract, architecture diagram, and 3-phase roadmap.
- [`adrs/`](adrs/) — Architecture Decision Records:
  - [`001-local-first-markdown-and-sqlite-index.md`](adrs/001-local-first-markdown-and-sqlite-index.md)
  - [`002-shared-gph-core-library.md`](adrs/002-shared-gph-core-library.md)
  - [`003-tauri-v2-rich-text-gui.md`](adrs/003-tauri-v2-rich-text-gui.md)
  - [`004-gpui-native-alternative-edition.md`](adrs/004-gpui-native-alternative-edition.md)
- [`tasks/`](tasks/) — Feature-by-feature `requirements.md`, `design.md`, and `tasks.md`:
  - `01-vault-core/` (Phase 1)
  - `02-markdown-links-tags/` (Phase 1)
  - `03-sqlite-fts-index/` (Phase 1)
  - `04-cli-commands/` (Phase 1)
  - `05-tui-viewer-and-editor/` (Phase 1)
  - `06-tauri-gui-shell/` (Phase 2)
  - `07-tauri-rich-text-editor/` (Phase 2)
  - `08-gpui-native-shell/` (Phase 3)
  - `09-gpui-markdown-editor/` (Phase 3)

## Phase Status

- **Phase 0** — Repo setup & `gph-docs` scaffolding (current)
- **Phase 1** — `gph-core` + `gph` CLI & TUI (pending Phase 0 approval)
- **Phase 2** — `gph-gui` (Tauri v2 + rich-text editor) (pending Phase 1 approval)
- **Phase 3** — `gph-gpui` (pure-Rust GPUI native edition) (pending Phase 2 approval)

## Validation

When the `spec` CLI is available locally, validate this repository with:

```bash
spec check --strict
```
