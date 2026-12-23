# 14 — Media Attachments & Transclusion Embeds: Tasks

- [x] Add `attachments/` config and `Vault::save_attachment` helper in `gph-core`.
- [x] Add `![[target]]` embed parser and cycle-safe transclusion resolver in `gph-core`.
- [x] Render embedded images inline in `gph-gpui` (and backend `resolve_embed`/`save_attachment` in `gph-gui`).
- [x] Support clipboard image paste in `gph-gui` (saves to `attachments/` and inserts `![[...]]`).
- [x] Add PDF/audio embed cards in `gph-gpui` (and extend to `gph-gui` frontend next).
