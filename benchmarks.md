# Graphene (`gph`) — Build Sizes & Idle Memory Benchmarks

Measured on **macOS (Apple Silicon / arm64)**. Update this file after each release build or major dependency change.

## Latest Measurements (2026-12-25 — Post-AI Track `20`–`24` & `gph-gui` AI UI)

| Edition | Stack & Build Profile | Release Binary Size | Exact Bytes | Idle RSS / `MEM` | Notes |
| --- | --- | --- | --- | --- | --- |
| **`gph` (CLI + TUI, offline)** | Rust + `clap` v4 + `ratatui` + `unicode-width` + `gph-core` (SQLite/FTS5 + `syntect`), `lto = true`, `strip = true` | **`5.4 MB`** | `5,675,872` | **`8.4 MB`** *(prev. RSS)* | Default minimal offline build (no TLS/HTTP client). |
| **`gph` (CLI + TUI, `+ai`)** | Same + `--features ai` (`reqwest` + `rustls-tls`, `keyring`, `dirs`) | **`7.6 MB`** | `7,978,432` | — | Adds `proofread`, `verify`, `mermaid`, `ask`, `links-suggest`, `digest`. |
| **`gph-gpui` (GPUI, `+ai`)** | Pure Rust + `gpui 0.3.0` (`runtime_shaders`, `font-kit`) + `gph-mermaid` + `gph-core` (`ai`), `lto = "thin"`, `strip = true` | **`16.6 MB`** | `17,403,984` | **`29 MB` `MEM`** (`91.4 MB` RSS) | Zero WebView, 1 process; full desktop polish (`25`–`30`) + AI tools (`20`–`24`). |
| **`gph-gui` (Tauri v2, `+ai`)** | Tauri `v2.13.1` + React 19 + CodeMirror 6 + `highlight.js` + `mermaid` + `gph-core` (`ai`) | **`17.0 MB`** + `6.4 MB` `dist/` | `17,774,816` | **`29 MB` `MEM`** (`102.4 MB` RSS, main proc) | Full `mermaid.js` + CM6 + all 8 AI IPC commands wired in `SettingsModal` & `AiPanel`. |

## Comparison vs. Obsidian (1.6.7, Electron)

Measured on the same **macOS (Apple Silicon / arm64)** machine (`/Applications/Obsidian.app`).

| App | Runtime | Disk Size | Ratio vs Obsidian | Memory (`MEM` Footprint) | Ratio vs Obsidian | Processes |
| --- | --- | --- | --- | --- | --- | --- |
| **`gph` (CLI + TUI)** | Pure Rust (`ratatui` + `gph-core`) | **`5.4 MB`** (`7.6 MB` `+ai`) | **~79× smaller** | **`8.4 MB`** *(prev. RSS)* | **~54× less RAM** | 1 |
| **`gph-gpui` (GPUI)** | Pure Rust (`gpui` + `usvg`/`resvg`, zero WebView) | **`16.6 MB`** | **~26× smaller** | **`29 MB`** (`91.4 MB` RSS) | **~15.6× less `MEM`** | 1 |
| **`gph-gui` (Tauri v2)** | Rust + OS `WKWebView` (React + CM6 + `mermaid.js`) | **`17.0 MB`** + `6.4 MB` `dist/` | **~25× smaller** *(binary)* | **`29 MB`** *(main proc only)* | **~15.6× less** *(excl. WebView helper)* | 2+ |
| **Obsidian `1.6.7`** | Electron (Chromium + Node.js) | **`427 MB`** (`436,904 KB`) | Baseline (1×) | **`452 MB`** *(MEM across 4 procs)* | Baseline (1×) | 4 |

### Obsidian `1.6.7` Process Breakdown (`top -l 1 -stats pid,mem,cmprs,command`)

| Process | Physical Footprint (`MEM`) | Compressed (`CMPRS`) | Uncompressed RSS (`ps`) |
| --- | --- | --- | --- |
| `Obsidian` (main) | `108 MB` | `94 MB` | `33.8 MB` (`34,576 KB`) |
| `Obsidian Helper (Renderer)` | `211 MB` | `204 MB` | `16.1 MB` (`16,512 KB`) |
| `Obsidian Helper (GPU)` | `120 MB` | `49 MB` | `17.0 MB` (`17,392 KB`) |
| `Obsidian Helper (Network)` | `13 MB` | `10 MB` | `12.3 MB` (`12,624 KB`) |
| **Total** | **`452 MB`** | **`357 MB`** | **`79.2 MB`** (`81,104 KB`) |

> Note: macOS aggressively compresses idle background Electron processes; `MEM` (physical footprint) reflects the real memory cost better than raw `ps` RSS alone.

## Takeaways

- **`gph` (CLI + TUI)** is the smallest and lightest: **`5.3 MB`** binary (**~81× smaller** than Obsidian), **`8.4 MB`** idle RAM (**~54× less** than Obsidian's `452 MB` footprint).
- **`gph-gpui`** is **~32× smaller on disk** than Obsidian (`13.3 MB` vs `427 MB`), uses **~6.7× less memory** (`67.4 MB` vs `452 MB`), and runs as a **single native process** with zero WebView/Chromium dependency and built-in vector SVG Mermaid rendering.
- **`gph-gui`** provides the most mature bidirectional Arabic/RTL and emoji IME editing via CodeMirror 6 + OS WebView while avoiding Electron's bundled Chromium runtime.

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
| 2026-12-21 | Feature 10 (link refactoring on rename & Unlinked Mentions panel) | `13.4 MB` (`14,015,152` B) | `+49.9 KB` |
| 2026-12-21 | Feature 11 (tables, callouts, clickable tasks, math, footnotes) | `13.4 MB` (`14,048,208` B) | `+33.1 KB` |
| 2026-12-22 | Feature 17 (`EditorLineElement` shaped `WrappedLine` hit-testing & painting) | `13.4 MB` (`14,064,992` B) | `+16.8 KB` |
| 2026-12-22 | Feature 12 (Outline, Bookmarks, nested tags) + 0-warning cleanup | `13.4 MB` (`14,098,320` B) | `+33.3 KB` |
| 2026-12-22 | Feature 13 (Templates sidebar picker & Properties chips bar) | `13.5 MB` (`14,148,592` B) | `+50.3 KB` |
| 2026-12-22 | Feature 14 (inline images, transclusion & PDF/audio embed cards) | `13.5 MB` (`14,181,872` B) | `+33.3 KB` |
| 2026-12-22 | Feature 15 (interactive Graph View modal: Global/Local/Orphans) | `13.6 MB` (`14,265,728` B) | `+83.9 KB` |
| 2026-12-22 | Feature 16 (tabs, history, `Cmd+P` Command Palette, workspace restore) | `13.6 MB` (`14,298,912` B) | `+33.2 KB` |
| 2026-12-22 | Feature 18 (JSON Canvas v1.0 `.canvas` sidebar & SVG viewer) | `13.7 MB` (`14,382,800` B) | `+83.9 KB` |
| 2026-12-23 | Polish (`LivePreview` mode & pinned secondary split note) | `13.7 MB` (`14,415,872` B) | `+33.1 KB` |
| 2026-12-23 | `653a687` (preview image & SVG aspect-ratio sizing fix) | `13.7 MB` (`14,415,936` B) | `+64 B` |
| 2026-12-23 | `f5d5ecc` (Phase 1 overhaul: modular split + widget kit) | `13.7 MB` (`14,415,936` B) | `0 B` |
| 2026-12-23 | `2c4d6cd` (Phase 2 overhaul: syntax highlight, blink, auto-scroll, `Cmd+F`, indent, auto-pair) | `13.8 MB` (`14,482,176` B) | `+64.7 KB` |
| 2026-12-23 | `6151fdb` (Phase 3 overhaul: OS menus, pane resize, scrollbars, context menus, drag-drop) | `13.9 MB` (`14,565,200` B) | `+81.1 KB` |
| 2026-12-23 | Phase 4 overhaul (richer `LivePreview`, HTML export, Escape stack polish) | `13.9 MB` (`14,598,800` B) | `+32.8 KB` |
| 2026-12-25 | `f760317` (Feature 25: reusable `TextInput` widget across 9 inputs) | `13.9 MB` (`14,615,328` B) | `+16.1 KB` |
| 2026-12-25 | `98b95a2` (Feature 26: center split divider & draggable scrollbars) | `14.0 MB` (`14,648,416` B) | `+32.3 KB` |
| 2026-12-25 | `d3a40d4` (Feature 27: tab/folder context menus & in-app DnD) | `14.0 MB` (`14,681,600` B) | `+32.4 KB` |
| 2026-12-25 | `8bf8982` (Feature 28: selectable Preview & code `Copy` button) | `14.0 MB` (`14,698,208` B) | `+16.2 KB` |
| 2026-12-25 | `fb76778` (Feature 29: syntax cache, line memo, menu accelerators, HTML Save-As) | `14.0 MB` (`14,731,520` B) | `+32.5 KB` |
| 2026-12-25 | `d6da702` (AI Track `20`–`24` enabled: `reqwest` + `rustls-tls` + `keyring`) | `16.6 MB` (`17,403,984` B) | `+2.55 MB` |

## Build Size History (`gph`)

| Date | Commit / Milestone | Binary Size | Change |
| --- | --- | --- | --- |
| 2026-12-21 | `098ab45` (Phase 1 baseline) | `3.3 MB` (`3,442,992` B) | Baseline |
| 2026-12-21 | Milestone 1 (`new --folder`, `mv`, `rm`, backlink snippets) | `3.3 MB` (`3,476,112` B) | `+32.3 KB` |
| 2026-12-21 | `9a89c7e` (TUI cursor alignment with `unicode-width`, consistent gutter) | `3.3 MB` (`3,476,096` B) | `-16 B` |
| 2026-12-21 | Feature 10 (`mv --dry-run` link refactoring, `mentions`, `#^block-id`) | `5.3 MB` (`5,543,552` B) | `+33.1 KB` |
| 2026-12-22 | Feature 12 (outline, bookmarks, nested tags, `gph tag rename`) | `5.3 MB` (`5,560,064` B) | `+16.5 KB` |
| 2026-12-22 | Feature 13 (`new --template`, `daily_template`, frontmatter props) | `5.3 MB` (`5,560,080` B) | `+16 B` |
| 2026-12-22 | Feature 15 (`gph export --graph` force-directed layout) | `5.3 MB` (`5,609,728` B) | `+49.6 KB` |
| 2026-12-23 | Feature 19 (`gph export --html` & `gph query` DSL) | `5.4 MB` (`5,675,872` B) | `+66.1 KB` |

## How to Reproduce

```bash
# Binary sizes (macOS)
ls -lh gph/target/release/gph \
       gph-gui/src-tauri/target/release/gph-gui \
       gph-gpui/target/release/gph-gpui

# Idle RSS (sample 2 seconds after launch)
ps -o rss= -p <PID>

# Obsidian disk size & full memory footprint (includes compressed pages)
du -sh /Applications/Obsidian.app
top -l 1 -pid <MAIN> -pid <GPU> -pid <NET> -pid <RENDERER> -stats pid,mem,cmprs,command
```
