# 01 — Vault Core: Requirements

- **Phase:** 1
- **Repository:** `gph` (`gph-core`)

## Functional Requirements

1. Initialize a new Graphene vault in any directory (`gph init`), creating `.gph/config.toml` and leaving existing `.md` files untouched.
2. Discover the active vault from an explicit path, environment variable, or by walking up parent directories looking for `.gph/`.
3. Recursively scan `.md` files using `walkdir` (or `ignore`), skipping `.gph/`, `.git/`, and user-configured ignored directories.
4. Provide CRUD operations on notes: create (`new`), read, update/save, and resolve relative paths safely within the vault root.
5. Support daily notes using a configurable folder (default `daily/`) and date format (`YYYY-MM-DD.md`), creating the file if it does not exist.
6. Preserve UTF-8 content verbatim, including Arabic/RTL text and emojis.

## Non-Functional Requirements

- No dependency on UI or CLI crates (`clap`, `ratatui`, `crossterm`, `tauri`, `gpui`).
- Safe path handling preventing directory traversal outside the vault root.
- Cross-platform path normalization (using `/` in stored relative paths and database keys).
