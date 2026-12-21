# 16 — Workspace Tabs, Splits & Command Palette: Design

- **Modules:** `gph-gui/src/components/{Tabs,CommandPalette}.tsx`, `gph-gpui/src/main.rs`

## Architecture

- Introduce a `TabState { path, buffer, history_back, history_forward, view_mode }` list in both desktop apps.
- Command Palette reuses the fuzzy matching logic from Quick Switcher (`Cmd+K`), bound to `Cmd+P` with action descriptions and shortcut badges.
- Workspace state serialized to `.gph/workspace.json` on clean exit and debounced tab changes.
