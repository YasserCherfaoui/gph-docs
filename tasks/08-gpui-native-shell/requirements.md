# 08 — GPUI Native Shell: Requirements

- **Phase:** 3
- **Repository:** `gph-gpui`

## Functional Requirements

1. Standalone, zero-WebView, GPU-accelerated native desktop app built on `zed-industries/gpui`.
2. Wired directly to the exact same `gph-core` library crate used by `gph` and `gph-gui`.
3. Opens the exact same plain `.md` vault folder and `.gph/` metadata format with zero migration.
4. Provides:
   - Vault file tree sidebar.
   - Instant search bar/overlay backed by `gph-core` FTS5.
   - Daily note action.
   - Backlinks panel with click-to-open navigation.
5. Measure and document binary size and idle memory compared to `gph` (CLI/TUI) and `gph-gui` (Tauri).
