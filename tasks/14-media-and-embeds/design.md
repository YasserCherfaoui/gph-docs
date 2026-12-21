# 14 — Media Attachments & Transclusion Embeds: Design

- **Modules:** `crates/gph-core/src/embeds.rs`, `gph-gui`, `gph-gpui`

## Architecture

- `Vault::save_attachment(bytes, suggested_name) -> String` deduplicates filenames safely inside `attachments/`.
- Embed resolver handles Obsidian `![[target]]` syntax and standard Markdown `![alt](path)` relative to the vault root or active note directory.
- Transclusion tracks a `HashSet<String>` visited stack to prevent infinite recursive embeds (`A` embeds `B` embeds `A`).
- `gph-gpui` renders local raster/SVG images natively via `gpui::img(PathBuf)`.
