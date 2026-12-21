# 01 — Vault Core: Design

- **Module:** `gph_core::vault` and `gph_core::config`

## Key Types

- `VaultConfig` (`serde` + `toml`):
  - `daily_dir: String` (default: `"daily"`)
  - `daily_format: String` (default: `"%Y-%m-%d"`)
  - `ignored_dirs: Vec<String>` (default: `[".git", ".gph", ".obsidian", "node_modules"]`)
- `NoteMeta`:
  - `path: String` (vault-relative, forward slashes)
  - `title: String` (from frontmatter, first H1, or filename stem)
  - `size_bytes: u64`
  - `modified_unix: i64`
- `Vault`:
  - `root: PathBuf`
  - `config: VaultConfig`
  - Methods: `init(path)`, `open(path)`, `discover(start)`, `list_notes()`, `read_note(rel_path)`, `write_note(rel_path, content)`, `create_note(title)`, `ensure_daily_note(date)`.

## File Naming & Slug Safety

- Note titles are sanitized into safe filenames (preserving Unicode letters such as Arabic while stripping OS-reserved characters `/ \ : * ? " < > |`).
- Duplicate titles do not silently overwrite existing files; callers receive a clear error or handle opening the existing note.
