# 06 — Tauri GUI Shell: Requirements

- **Phase:** 2
- **Repository:** `gph-gui`

## Functional Requirements

1. Standalone Tauri v2 (`2.13.x`) + React + Vite + TypeScript desktop app.
2. Connect directly to `gph-core` via typed Tauri IPC commands (zero duplicate vault, parsing, or indexing logic).
3. Support opening/switching local vault folders and initializing a vault if needed.
4. Provide:
   - Sidebar file tree displaying vault folders and `.md` notes.
   - Instant search bar backed by `gph-core` FTS5 search.
   - Daily note button (creates or opens today's daily note).
   - Backlinks panel showing incoming links and clickable navigation.
   - Tag browser listing vault tags with counts.
5. Support cross-platform builds (macOS, Linux, Windows).
