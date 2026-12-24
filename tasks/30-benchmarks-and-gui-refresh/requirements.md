# Requirements — Benchmarks Refresh & `gph-gui` Rebuild

## Problem
`gph-docs/benchmarks.md` currently lists a stale `gph-gpui` idle RSS (`67.4 MB`, measured pre-`syntect`/overhaul) and a pre-`mermaid.js` `gph-gui` native release binary size.

## Requirements
1. Rebuild `gph-gui` release binary (with `mermaid.js` and latest `gph-core`) and record exact bytes.
2. Measure fresh idle RSS and macOS `MEM` footprint for `gph`, `gph-gpui`, and `gph-gui` (including WebView helper process for `gph-gui`) on the same machine.
3. Update `gph-docs/benchmarks.md` with exact measured numbers and remove all stale `(pre-syntect)` / `(pending rebuild)` notes.
4. Confirm all 5 repos pass checks with 0 warnings, 0 errors.
