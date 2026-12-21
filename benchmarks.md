# Graphene (`gph`) — Build Sizes & Idle Memory Benchmarks

Measured on **macOS (Apple Silicon / arm64)**. Update this file after each release build or major dependency change.

## Latest Measurements (2026-12-21 — Milestone 2)

| Edition | Stack & Build Profile | Artifact Size | Exact Bytes | Idle RSS (RAM) | Notes |
| --- | --- | --- | --- | --- | --- |
| **`gph` (CLI + TUI)** | Rust + `clap` v4 + `ratatui` + `unicode-width` + `gph-core` (bundled SQLite/FTS5), `lto = true`, `strip = true` | **`3.3 MB`** | `3,476,096` | **`8.4 MB`** (`8,576 KB`) | Terminal session (80×24 PTY, 1 note vault) |
| **`gph-gui` (Tauri v2)** | Tauri `v2.13.1` + React 19 + Vite 6 + CodeMirror 6 (`@codemirror/autocomplete`) + `notify` + `gph-core` | **`816 KB`** `dist/` | *(frontend only)* | *Not yet measured* | JS bundle `819.73 kB` (`272.75 kB` gzip), CSS `5.54 kB`. Native release `.app`/binary + WKWebView RSS scheduled for Milestone 4 (`npm run tauri build`). |
| **`gph-gpui` (GPUI)** | Pure Rust + `gpui 0.3.0` + `gpui_platform 0.3.0` (`runtime_shaders`, `font-kit`) + `notify` + `pulldown-cmark` + `gph-core`, `lto = "thin"`, `strip = true` | **`9.3 MB`** | `9,753,552` | **`66.9 MB`** (`68,512 KB`) | Zero WebView; adds `[[wiki-link]]` autocomplete, `Cmd+B/I/E//`, smart lists, inline preview spans, 700ms auto-save, and per-line RTL alignment. |

## Build Size History (`gph-gpui`)

| Date | Commit / Milestone | Binary Size | Change |
| --- | --- | --- | --- |
| 2026-12-21 | `9496ba0` (initial MVP, no `font-kit`) | `8.9 MB` | Baseline |
| 2026-12-21 | `690ada3` (enabled `font-kit` for macOS text) | `9.0 MB` | `+0.1 MB` |
| 2026-12-21 | `280af0d` (added `rfd`, `dirs`, `pulldown-cmark`, undo/selection/preview) | `9.2 MB` (`9,618,576` B) | `+0.2 MB` |
| 2026-12-21 | Milestone 1 (`notify` watcher, rename/delete/folder CRUD, backlink snippets) | `9.3 MB` (`9,721,200` B) | `+0.1 MB` |
| 2026-12-21 | `b9ad510` (removed `rfd`, native async `prompt_for_paths`) | `9.3 MB` (`9,720,464` B) | `-0.7 KB` |
| 2026-12-21 | Milestone 2 (autocomplete, inline spans, smart lists, RTL, auto-save) | `9.3 MB` (`9,753,552` B) | `+32.3 KB` |

## Build Size History (`gph`)

| Date | Commit / Milestone | Binary Size | Change |
| --- | --- | --- | --- |
| 2026-12-21 | `098ab45` (Phase 1 baseline) | `3.3 MB` (`3,442,992` B) | Baseline |
| 2026-12-21 | Milestone 1 (`new --folder`, `mv`, `rm`, backlink snippets) | `3.3 MB` (`3,476,112` B) | `+32.3 KB` |

## How to Reproduce

```bash
# Binary sizes (macOS)
ls -lh gph/target/release/gph gph-gpui/target/release/gph-gpui
du -sh gph-gui/dist

# Idle RSS (sample 2 seconds after launch)
ps -o rss= -p <PID>
```
