# 19 — Export, Structured Queries, Plugins & Sync: Requirements

- **Phase:** 6 (Ecosystem & Long-Term Roadmap)
- **Repository:** `gph-core`, `gph`, `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Rich Export:** Export single notes or entire vaults to standalone **HTML** (with embedded CSS + rendered Mermaid SVGs) and printable **PDF**.
2. **Structured Queries (Dataview/Bases-lite):** Support fenced `gph-query` blocks that query `.gph/index.db` by tag, folder, or frontmatter property and render live tables/lists.
3. **Plugin / Extension API:** Evaluate a minimal, sandboxed plugin model (Lua or WASM) without adding Node.js/Electron bloat.
4. **Cross-Device Sync Guide & Integration:** Document zero-cost sync options (Git, Syncthing, iCloud Drive, WebDAV) and plan optional encrypted sync.
5. **Mobile Roadmap:** Scope future iOS/Android companion approach reading the same plain `.md` vault.
