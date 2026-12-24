# Requirements — Editor Performance, Export Dialog & Menu Shortcuts (`gph-gpui`)

## Problem
Three polish items remain for large notes and native OS integration:
1. `build_fenced_code_runs` re-runs `syntect` on every frame during rendering.
2. HTML export writes straight to `exports/<note>.html` without a native Save dialog, and there is no PDF print export path.
3. Native OS menu items do not display keyboard accelerator hints (`Cmd+S`, `Cmd+F`, `Cmd+N`, etc.).

## Requirements
1. Cache fenced-code `syntect` highlight runs on `GrapheneApp`, invalidating only when buffer content or `dark_mode` changes.
2. Avoid redundant double `shape_text` work in `EditorLineElement` by reusing the shaped line / width cache where unchanged.
3. Add native Save-As path prompt for HTML export (fallback to `exports/<note>.html` if canceled/unsupported) and display OS menu keybindings via `cx.bind_keys(...)`.
4. Add a smoke test verifying HTML export & syntax cache invalidation.
