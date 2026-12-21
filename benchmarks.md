# Graphene (`gph`) — Build Sizes & Idle Memory Benchmarks

Measured on **macOS (Apple Silicon / arm64)**. Update this file after each release build or major dependency change.

## Latest Measurements (2026-12-21 — Syntax Highlighting, Mermaid & GPUI Selection)

| Edition | Stack & Build Profile | Release Binary Size | Exact Bytes | Idle RSS (RAM) | Notes |
| --- | --- | --- | --- | --- | --- |
| **`gph` (CLI + TUI)** | Rust + `clap` v4 + `ratatui` + `unicode-width` + `gph-core` (bundled SQLite/FTS5 + `syntect v5.3.0` + `ThemeConfig`), `lto = true`, `strip = true` | **`5.3 MB`** | `5,510,480` | **`8.4 MB`** *(pre-syntect)* | Adds `gph theme {show,init,set-preset}` (`.gph/theme.toml` / `theme.json`). |
| **`gph-gpui` (GPUI)** | Pure Rust + `gpui 0.3.0` + `gpui_platform 0.3.0` (`runtime_shaders`, `font-kit`) + `notify` + `pulldown-cmark` + `gph-mermaid` + `gph-core` (`syntect` + `ThemeConfig`), `lto = "thin"`, `strip = true` | **`13.3 MB`** | `13,965,280` | **`67.4 MB`** *(pre-syntect)* | Zero WebView; real vector SVG Mermaid rendering (`usvg`/`resvg`) for 11 diagram types + pan/drag/wheel-zoom/source viewer, mouse selection, scrolling. |
| **`gph-gui` (Tauri v2)** | Tauri `v2.13.1` + React 19 + Vite 6 + CodeMirror 6 (`@codemirror/language-data`) + `highlight.js` + `mermaid` + `notify` + `gph-core` | **`6.4 MB` `dist/`** *(native binary pending rebuild)* | — | **`101.1 MB`** *(prev. main process)* | Full `mermaid.js` SVG rendering + `highlight.js` preview + CodeMirror 6 editor code highlighting. |

## Takeaways

- **`gph` (CLI + TUI)** is the smallest and lightest: **3.3 MB** binary, **8.4 MB** RAM.
- **`gph-gpui`** is **~30% smaller on disk** (`9.3 MB` vs `13.3 MB`) and uses **~33% less main-process RAM** (`67.4 MB` vs `101.1 MB`, even before counting Tauri's separate `WKWebView` helper process), with zero WebView dependency.
- **`gph-gui`** provides the most mature bidirectional Arabic/RTL and emoji IME editing via CodeMirror 6 + OS WebView.

## Build Size History (`gph-gpui`)

| Date | Commit / Milestone | Binary Size | Change |
| --- | --- | --- | --- |
| 2026-12-21 | `9496ba0` (initial MVP, no `font-kit`) | `8.9 MB` | Baseline |
| 2026-12-21 | `690ada3` (enabled `font-kit` for macOS text) | `9.0 MB` | `+0.1 MB` |
| 2026-12-21 | `280af0d` (added `rfd`, `dirs`, `pulldown-cmark`, undo/selection/preview) | `9.2 MB` (`9,618,576` B) | `+0.2 MB` |
| 2026-12-21 | Milestone 1 (`notify` watcher, rename/delete/folder CRUD, backlink snippets) | `9.3 MB` (`9,721,200` B) | `+0.1 MB` |
| 2026-12-21 | `b9ad510` (removed `rfd`, native async `prompt_for_paths`) | `9.3 MB` (`9,720,464` B) | `-0.7 KB` |
| 2026-12-21 | Milestone 2 (autocomplete, inline spans, smart lists, RTL, auto-save) | `9.3 MB` (`9,753,552` B) | `+32.3 KB` |
| 2026-12-21 | Milestones 3 & 4 (Quick Switcher, sort, frontmatter bar, theme, font zoom) | `9.3 MB` (`9,786,640` B) | `+32.3 KB` |
| 2026-12-21 | `gph-mermaid` integration (Flowchart, Sequence, State, Pie) | `10.4 MB` (`10,955,760` B) | `+83.9 KB` vs `10,871,872` B |
| 2026-12-21 | Native GPUI SVG Mermaid rendering (11 diagram types) | `13.3 MB` (`13,899,024` B) | `+2.8 MB` (`usvg`/`resvg` SVG rasterizer) |
| 2026-12-21 | Fullscreen Mermaid zoom/pan/copy-SVG viewer modal | `13.3 MB` (`13,948,640` B) | `+49.6 KB` |
| 2026-12-21 | Mouse drag/double/triple-click selection + scroll `min_h_0()` fixes | `13.3 MB` (`13,948,688` B) | `+48 B` |
| 2026-12-21 | Mermaid viewer drag-to-pan, wheel zoom, Source toggle & Copy Code | `13.3 MB` (`13,965,280` B) | `+16.6 KB` |

## Build Size History (`gph`)

| Date | Commit / Milestone | Binary Size | Change |
| --- | --- | --- | --- |
| 2026-12-21 | `098ab45` (Phase 1 baseline) | `3.3 MB` (`3,442,992` B) | Baseline |
| 2026-12-21 | Milestone 1 (`new --folder`, `mv`, `rm`, backlink snippets) | `3.3 MB` (`3,476,112` B) | `+32.3 KB` |
| 2026-12-21 | `9a89c7e` (TUI cursor alignment with `unicode-width`, consistent gutter) | `3.3 MB` (`3,476,096` B) | `-16 B` |

## How to Reproduce

```bash
# Binary sizes (macOS)
ls -lh gph/target/release/gph \
       gph-gui/src-tauri/target/release/gph-gui \
       gph-gpui/target/release/gph-gpui

# Idle RSS (sample 2 seconds after launch)
ps -o rss= -p <PID>
```
