# User Manual — `gph-gui` (Tauri v2 Desktop App)

## 1. Overview

`gph-gui` is the cross-platform graphical desktop edition of **Graphene**, built with **Tauri v2**, **React + Vite + TypeScript**, and **CodeMirror 6**. It calls the exact same `gph-core` Rust library as `gph` and `gph-gpui`, so you can switch interfaces on the same vault folder at any time.

## 2. Prerequisites & Running from Source

Make sure `gph` and `gph-gui` are cloned as sibling folders:

```text
graphene/
├── gph/
├── gph-gui/
└── gph-docs/
```

Install dependencies and launch:

```bash
cd gph-gui
npm install
npm run tauri dev
```

For a production build:

```bash
npm run tauri build
```

## 3. Opening or Creating a Vault

1. Click **Open Vault** (or **Switch Vault**) in the left sidebar.
2. Select any local folder containing `.md` files (or an empty folder to start a new vault).
3. `gph-gui` initializes `.gph/config.toml` if absent, builds/syncs `.gph/index.db`, and remembers the last opened vault across restarts.

## 4. Interface Overview

### Left Sidebar
- **Open / Switch Vault** — Choose a vault folder via native OS dialog.
- **Daily** — Open or create today's daily note (`daily/YYYY-MM-DD.md`).
- **New** — Prompt for a title and create a new plain `.md` note.
- **Instant Search** — Debounced full-text FTS5 search across all notes (including Arabic/Unicode).
- **File Tree** — Notes grouped by folder.
- **Tags** — Click any `#tag` pill to filter notes via search.

### Center Editor & Preview Pane
- **Edit / Split / Preview** toggle in the top bar:
  - **Edit:** Full-width CodeMirror 6 editor.
  - **Split:** Side-by-side editor and live rendered Markdown preview.
  - **Preview:** Full-width rendered Markdown preview.
- **Lossless Plain `.md`:** The editor never wraps or destructively reformats your Markdown files.
- **Arabic / RTL & Emoji Support:** Each line automatically resolves text direction (`perLineTextDirection: true`), and preview blocks use `dir="auto"` with native emoji fallback fonts.
- **`[[wiki-links]]` & `#tags`:**
  - Highlighted directly in the editor.
  - **`Cmd/Ctrl+Click`** a `[[wiki-link]]` in the editor — or click it in Preview — to open the linked note (or create it if missing).
- **Saving:**
  - Changes auto-save after **700ms** of inactivity.
  - Press **`Cmd/Ctrl+S`** (or click **Save**) to save immediately.
  - An amber dot (`●`) next to the filename indicates unsaved changes.

### Right Links Panel
- **Backlinks:** Every note that links to the active note (click to jump).
- **Outgoing:** Every `[[wiki-link]]` inside the active note (muted if unresolved; click to open or create).

- **Sort & Quick Switcher:** Toggle **A–Z** vs **Recent**, expand/collapse **Recent (5)**, or press **`Cmd/Ctrl+O`** / **`Cmd/Ctrl+P`** for fuzzy jump-to-note.
- **Per-Folder Creation, Rename & Delete:** Click `+` next to any folder to create a note inside it; use the top bar buttons to rename/move or delete the active note.
- **Live External Sync:** Watches `.md` files via `notify` so edits from Obsidian, VS Code, or `gph` CLI refresh automatically.
- **Theme & Font Zoom:** Toggle **Dark / Light** theme in the sidebar header; zoom editor text with `Cmd/Ctrl+=`, `Cmd/Ctrl+-`, and `Cmd/Ctrl+0`.
- **Frontmatter Bar:** Compact read-only bar above the editor showing YAML `title` and `tags` when present.
- **Formatting Shortcuts & Autocomplete:** `[[` triggers live wiki-link autocomplete; `Cmd/Ctrl+B` (**bold**), `Cmd/Ctrl+I` (*italic*), `Cmd/Ctrl+E` (`` `code` ``).
- **Syntax Highlighting & Mermaid Diagrams:** Fenced code blocks are highlighted in both Editor (`@codemirror/language-data`) and Preview (`highlight.js`). `mermaid` fenced blocks render as live theme-aware SVGs in Preview.
- **Backlink Context Snippets:** Displays the exact line containing each backlink beneath the source filename.

## 5. Compatibility Notes

- Existing Obsidian vaults work out of the box (`.obsidian/` is ignored by default).
- Notes edited in `gph-gui` appear immediately in `gph` (CLI/TUI) and `gph-gpui` without migration.
