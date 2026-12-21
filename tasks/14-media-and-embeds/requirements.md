# 14 — Media Attachments & Transclusion Embeds: Requirements

- **Phase:** 4 (Obsidian Parity)
- **Repository:** `gph-core`, `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Image Paste & Drag-and-Drop:** Pasting or dropping an image saves it into a configurable attachments folder (default: `attachments/`) and inserts `![[filename.png]]` at the cursor.
2. **Media Rendering:** Render embedded images (`png`, `jpg`, `jpeg`, `gif`, `webp`, `svg`) inline in preview with responsive sizing and lightbox expand.
3. **Note & Section Transclusion:** Resolve `![[other-note]]` and `![[other-note#Heading]]` inline in preview with cycle protection (max depth limit).
4. **PDF / Audio Links:** Render clean preview cards or native players for embedded `.pdf`, `.mp3`, `.wav`, and `.m4a` attachments (where supported by the frontend).
