# Design — Benchmarks Refresh & `gph-gui` Rebuild

- Run `npm run build` + `cargo tauri build` (or `src-tauri` release build) in `gph-gui/`.
- Measure binary sizes with `stat -f "%z"` and idle memory with `top -l 1 -stats pid,mem,cmprs,command` / `ps -o rss=` 2–3 seconds after launch.
- Record all figures in `gph-docs/benchmarks.md` alongside Obsidian `1.6.7` baseline without estimating or fabricating values.
