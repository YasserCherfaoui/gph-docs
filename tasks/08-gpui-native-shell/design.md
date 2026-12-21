# 08 — GPUI Native Shell: Design

- **Framework:** `zed-industries/gpui` (pure Rust).
- **Shared Core:** `gph-core` (no duplicated vault/search/index logic).

## Application State

- Root GPUI view owns `Vault` + `Index` handle, active note path, note tree state, search modal state, and backlinks state.
- Actions and keyboard shortcuts mirror `gph` TUI conventions where natural (`Cmd/Ctrl+K` or `/` for search, `Cmd/Ctrl+D` for daily note, `Cmd/Ctrl+N` for new note).
