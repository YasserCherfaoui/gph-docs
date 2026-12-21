# Graphene (`gph`) — System Overview Specification

## 1. Mission

**`gph` (Graphene)** is a lightweight, local-first, cross-platform (macOS, Linux, Windows) Markdown knowledge base and Obsidian alternative. Every note is stored as a plain UTF-8 `.md` file inside a user-chosen local folder with zero proprietary wrapping or lock-in.

## 2. Core Principles

1. **Plain `.md` Vault Compatibility**
   - Any folder containing Markdown files is a valid Graphene vault.
   - Notes remain 100% readable and editable in Obsidian, VS Code, Neovim, or any text editor.
   - Metadata such as YAML frontmatter, `#tags`, and `[[wiki-links]]` is never rewritten destructively.
   - Derived index data lives in an ephemeral, rebuildable SQLite database (`.gph/index.db`) inside the vault root (safely git-ignorable and disposable).
2. **One Shared Core, Three Interfaces**
   - All vault operations, parsing, indexing, daily-note rules, and graph queries live in a single Rust library crate: `gph-core`.
   - Three independent user interfaces consume `gph-core` directly without duplicating business logic.
3. **Full Multilingual & Modern Text Support**
   - UTF-8 everywhere: Arabic/RTL bidirectional text, emojis, CJK, and standard Markdown syntax are first-class citizens across storage, search, and editors.
4. **Strict Polyrepo Architecture**
   - Four separate repositories (`gph-docs`, `gph`, `gph-gui`, `gph-gpui`) rather than a monorepo.

## 3. High-Level Architecture

```mermaid
flowchart TD
    V["Local Vault Folder (plain .md files + optional .gph/index.db)"]
    Core["gph-core (Rust Library Crate in repo: gph)"]
    CLI["gph CLI & TUI (clap v4 + ratatui/crossterm)"]
    Tauri["gph-gui (Tauri v2 + React/Vite/TS + Rich-Text Editor)"]
    GPUI["gph-gpui (Pure-Rust zed-industries/gpui Native App)"]

    V <--> Core
    Core --> CLI
    Core --> Tauri
    Core --> GPUI
```

## 4. Phased Roadmap

### Phase 0 — Repo Setup & Documentation (`gph-docs`)
- Create public GitHub repos `gph-docs` and `gph` as sibling directories.
- Scaffold overview specification, ADRs `001`–`004`, and task folders `01`–`09`.
- Stop for user review and approval.

### Phase 1 — `gph-core` + `gph` CLI & TUI (repo: `gph`)
- Implement `gph-core`:
  - Vault initialization (`.gph/` config + `.gitignore` suggestion), scanning, note CRUD, daily notes.
  - YAML frontmatter extraction, `#tag` parsing, `[[wiki-link]]` parsing (including aliases and headings), and backlink resolution.
  - Bundled SQLite index (`rusqlite`) with FTS5 full-text search, tag index, and link graph.
- Implement `gph` binary:
  - CLI subcommands: `init`, `new <title>`, `daily`, `search <query>`, `links <note>`, `tags`, `export --json`, `completions <shell>`.
  - Interactive TUI (bare `gph`): file tree sidebar, Markdown viewer/editor, instant search popup, backlinks panel, keyboard shortcuts (`q`, `/`, `e`, `n`, `d`).
- Cross-platform CI (`ubuntu-latest`, `macos-latest`, `windows-latest`) and release workflow (4 targets + `.sha256` checksums).
- Verification: `cargo check`, `cargo test --locked`, `cargo build --release` (0 warnings, 0 errors), E2E smoke test in a temp vault.
- Update `gph-docs/tasks/01..05/` checkboxes to `[x]`, commit, push, and stop for approval.

### Phase 2 — `gph-gui` (repo: `gph-gui`)
- Tauri v2 (`2.13.x`) + React + Vite + TypeScript desktop application wired directly to `gph-core` via Tauri commands.
- Built-in rich-text Markdown editor (TipTap or CodeMirror 6 with live preview) that saves plain `.md` files with full support for `[[wiki-links]]`, `#tags`, Arabic/RTL text, and emojis.
- Sidebar file tree, instant search bar, daily note button, and backlinks panel.
- Update `gph-docs/tasks/06..07/` checkboxes to `[x]`, commit, push, and stop for approval.

### Phase 3 — `gph-gpui` (repo: `gph-gpui`)
- Pure-Rust, zero-WebView, GPU-accelerated desktop app built on standalone `zed-industries/gpui` wired to the exact same `gph-core`.
- Vault tree sidebar, instant search, backlinks panel, and built-in Markdown editor.
- Zero-migration interoperability with `gph-gui` and Obsidian on the same vault folder.
- Update `gph-docs/tasks/08..09/` checkboxes to `[x]`, commit, push, and deliver final comparison (binary size and idle memory across CLI/TUI, Tauri, and GPUI).

## 5. Non-Goals (Out of Scope for Initial Releases)

- Cloud sync server, user accounts, or proprietary backend services.
- Plugin marketplace runtime (may be considered after Phase 3).
- Mobile apps (iOS / Android).
- Binary/database-only note storage formats.
