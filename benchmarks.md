# Graphene (`gph`) — Build Sizes & Idle Memory Benchmarks

Measured on **macOS (Apple Silicon / arm64)**. Update this file after each release build or major dependency change.

## Latest Measurements (2026-12-21)

| Edition | Stack & Build Profile | Artifact Size | Exact Bytes | Idle RSS (RAM) | Notes |
| --- | --- | --- | --- | --- | --- |
| **`gph` (CLI + TUI)** | Rust + `clap` v4 + `ratatui` + `gph-core` (bundled SQLite/FTS5), `lto = true`, `strip = true` | **`3.3 MB`** | `3,442,992` | **`8.4 MB`** (`8,576 KB`) | Terminal session (80×24 PTY, 1 note vault) |
| **`gph-gui` (Tauri v2)** | Tauri `v2.13.1` + React 19 + Vite 6 + CodeMirror 6 + `gph-core` | **`780 KB`** `dist/` | *(frontend only)* | *Not yet measured* | JS bundle `785.99 kB` (`261.69 kB` gzip), CSS `5.11 kB`. Native release `.app`/binary + WKWebView RSS pending `npm run tauri build`. |
| **`gph-gpui` (GPUI)** | Pure Rust + `gpui 0.3.0` + `gpui_platform 0.3.0` (`runtime_shaders`, `font-kit`) + `rfd` + `pulldown-cmark` + `gph-core`, `lto = "thin"`, `strip = true` | **`9.2 MB`** | `9,618,576` | **`67.1 MB`** (`68,736 KB`) | Zero WebView; includes Metal runtime shaders, CoreText shaping, native folder dialog, and split preview. |

## Build Size History (`gph-gpui`)

| Date | Commit | Binary Size | Change |
| --- | --- | --- | --- |
| 2026-12-21 | `9496ba0` (initial MVP, no `font-kit`) | `8.9 MB` | Baseline |
| 2026-12-21 | `690ada3` (enabled `font-kit` for macOS text) | `9.0 MB` | `+0.1 MB` |
| 2026-12-21 | `280af0d` (added `rfd`, `dirs`, `pulldown-cmark`, undo/selection/preview) | `9.2 MB` (`9,618,576` B) | `+0.2 MB` |

## How to Reproduce

```bash
# Binary sizes (macOS)
ls -lh gph/target/release/gph gph-gpui/target/release/gph-gpui
du -sh gph-gui/dist

# Idle RSS (sample 2 seconds after launch)
ps -o rss= -p <PID>
```
