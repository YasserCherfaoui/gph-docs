# Graphene (`gph`) — Build Sizes & Idle Memory Benchmarks

Measured on **macOS (Apple Silicon / arm64)**. Update this file after each release build or major dependency change.

## Latest Measurements (2026-12-21 — Final M1–M4)

| Edition | Stack & Build Profile | Release Binary Size | Exact Bytes | Idle RSS (RAM) | Notes |
| --- | --- | --- | --- | --- | --- |
| **`gph` (CLI + TUI)** | Rust + `clap` v4 + `ratatui` + `unicode-width` + `gph-core` (bundled SQLite/FTS5), `lto = true`, `strip = true` | **`3.3 MB`** | `3,476,096` | **`8.4 MB`** (`8,576 KB`) | Terminal session (80×24 PTY, 1 note vault) |
| **`gph-gpui` (GPUI)** | Pure Rust + `gpui 0.3.0` + `gpui_platform 0.3.0` (`runtime_shaders`, `font-kit`) + `notify` + `pulldown-cmark` + `gph-core`, `lto = "thin"`, `strip = true` | **`9.3 MB`** | `9,786,640` | **`67.4 MB`** (`69,008 KB`) | Zero WebView; native async `prompt_for_paths`, Metal runtime shaders, CoreText shaping, split preview, autocomplete, quick switcher, themes. |
| **`gph-gui` (Tauri v2)** | Tauri `v2.13.1` + React 19 + Vite 6 + CodeMirror 6 (`@codemirror/autocomplete`) + `notify` + `gph-core` | **`13.3 MB`** *(includes `820 KB` `dist/`)* | `13,910,784` | **`101.1 MB`** (`103,568 KB`) | Main process RSS (note: macOS `WKWebView` also runs a separate helper process). JS bundle `825.24 kB` (`274.22 kB` gzip), CSS `6.80 kB`. |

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
