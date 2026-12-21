# gph-docs — Graphene Specification Book & User Manuals

Specifications, Architecture Decision Records (ADRs), phased task breakdowns, and **end-user manuals** for **`gph` (Graphene)** — a lightweight, local-first, cross-platform Markdown knowledge base and Obsidian alternative.

## Polyrepo Map

| Repository | Purpose | Status |
| --- | --- | --- |
| [`gph-docs`](https://github.com/YasserCherfaoui/gph-docs) | Specs book, ADRs (`001`–`004`), task plans (`01`–`09`), and user manuals | Complete |
| [`gph`](https://github.com/YasserCherfaoui/gph) | Shared Rust core (`gph-core`) + standalone `gph` CLI/TUI binary | Phase 1 Complete |
| [`gph-gui`](https://github.com/YasserCherfaoui/gph-gui) | Standalone Tauri v2 + React/Vite/TypeScript + CodeMirror 6 desktop app | Phase 2 Complete |
| [`gph-gpui`](https://github.com/YasserCherfaoui/gph-gpui) | Standalone pure-Rust, zero-WebView GPU-accelerated desktop app (`gpui`) | Phase 3 Complete |

## User Manuals

- [`manuals/gph-cli-tui.md`](manuals/gph-cli-tui.md) — Complete guide for `gph` CLI commands, vault config, and the interactive `ratatui` TUI.
- [`manuals/gph-gui.md`](manuals/gph-gui.md) — Complete guide for `gph-gui` (Tauri v2 + CodeMirror 6 desktop app).
- [`manuals/gph-gpui.md`](manuals/gph-gpui.md) — Complete guide for `gph-gpui` (pure-Rust GPUI native desktop app).

## Directory Structure

- [`specs/overview.md`](specs/overview.md) — High-level product vision, vault compatibility contract, architecture diagram, and 3-phase roadmap.
- [`benchmarks.md`](benchmarks.md) — Tracked build sizes and idle RAM (RSS) measurements across `gph`, `gph-gui`, and `gph-gpui`.
- [`adrs/`](adrs/) — Architecture Decision Records (`001`–`004`).
- [`manuals/`](manuals/) — End-user manuals for each edition of Graphene.
- [`tasks/`](tasks/) — Feature-by-feature `requirements.md`, `design.md`, and `tasks.md`:
  - `01-vault-core/` — `[x]` Complete
  - `02-markdown-links-tags/` — `[x]` Complete
  - `03-sqlite-fts-index/` — `[x]` Complete
  - `04-cli-commands/` — `[x]` Complete
  - `05-tui-viewer-and-editor/` — `[x]` Complete
  - `06-tauri-gui-shell/` — `[x]` Complete
  - `07-tauri-rich-text-editor/` — `[x]` Complete
  - `08-gpui-native-shell/` — `[x]` Complete
  - `09-gpui-markdown-editor/` — `[x]` Complete

## Shared Vault Compatibility

All three interfaces (`gph`, `gph-gui`, `gph-gpui`) read and write the **exact same plain `.md` files** and share the rebuildable `.gph/index.db` SQLite FTS5 index and `.gph/config.toml` configuration. You can switch between any edition — or Obsidian — on the same folder with zero migration.

## Validation

When the `spec` CLI is available locally, validate this repository with:

```bash
spec check --strict
```
