# 16 — Workspace Tabs, Splits & Command Palette: Requirements

- **Phase:** 5 (Workspace Polish)
- **Repository:** `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Multi-Tab Bar:** Open multiple notes simultaneously in tabs with close buttons, dirty indicators, and `Cmd+W` / `Cmd+Tab` switching.
2. **Navigation History:** Back (`Cmd+[`) and Forward (`Cmd+]`) stack recording visited notes per tab.
3. **Split Panes:** Side-by-side editing of two different notes simultaneously.
4. **Command Palette (`Cmd+P`):** Fuzzy-searchable launcher covering all app actions (new note, daily note, toggle theme, open graph, expand mermaid, switch vault, export, open settings, etc.).
5. **Session Restore:** Persist open tabs, active tab, and sidebar collapse states in `.gph/workspace.json` so reopening a vault restores your exact workspace.
