# User Manual — `gph-gpui` (Pure-Rust Native GPUI Edition)

## 1. Overview

`gph-gpui` is the alternative **zero-WebView, GPU-accelerated** desktop edition of **Graphene**, built on Zed's **`gpui` (`0.3.0`)** framework in pure Rust. It shares `gph-core` with `gph` and `gph-gui`, opening the exact same plain `.md` vault folders with zero migration.

## 2. Prerequisites & Building from Source

Make sure `gph` and `gph-gpui` are cloned as sibling folders:

```text
graphene/
├── gph/
├── gph-gpui/
└── gph-docs/
```

Build the release binary:

```bash
cd gph-gpui
cargo build --release --locked
```

> **macOS note:** `Cargo.toml` enables `gpui_platform` features `["runtime_shaders", "font-kit"]`.
> - `runtime_shaders` compiles Metal shaders at runtime so you do not need to download the Xcode `MetalToolchain` CLI component.
> - `font-kit` enables native macOS text rendering (`AppleTextSystem`). Without this feature, `gpui_platform_macos 0.3.0` uses a no-op text system and displays blank UI boxes without text.

## 3. Launching `gph-gpui`

Pass a vault folder path as the first argument:

```bash
./target/release/gph-gpui /path/to/your-vault
```

Or run from inside an existing vault directory (auto-discovers `.gph/`):

```bash
./target/release/gph-gpui
```

If no path is passed and no enclosing `.gph/` directory is found, `gph-gpui` initializes `./graphene-vault` in the current working directory.

## 4. Interface Overview

- **Left Sidebar (scrollable):**
  - **Open** — Native OS folder picker (`rfd`) to open or initialize any vault (remembers your last vault).
  - **Daily** — Open or create today's daily note (`daily/YYYY-MM-DD.md`).
  - **+ New** — Show the inline new-note title prompt (`Enter` to create).
  - **Search (`Cmd/Ctrl+K`)** — Click or press `Cmd/Ctrl+K`, type to search via `gph-core` SQLite FTS5, navigate with `↑`/`↓`, and press `Enter` to open.
  - **Collapsible Folder Tree** — Notes grouped by folder; click any folder header to expand/collapse.
  - **Clickable Tags** — Click any `#tag` pill to filter notes via search.
- **Center Pane (scrollable):**
  - Top bar shows the active note path (`●` when modified), **Edit / Split / Preview** view-mode switcher, and **Save** button.
  - Monospace editor with line numbers, active-line highlight, syntax tinting (headings, quotes, code fences, `[[wiki-links]]`), click-to-jump line focus, undo/redo, selection, clipboard, and auto-flush on note switch.
  - Live `pulldown-cmark` preview rendering H1–H6, lists, blockquotes, fenced code blocks, horizontal rules, and **clickable `[[wiki-links]]`**.
- **Right Panel (scrollable):**
  - **Backlinks** — Click any incoming note to navigate directly.
  - **Outgoing** — Click any `[[wiki-link]]` to open the target note (or create it if unresolved).
- **Status Bar:** Shows the latest action, save status, or error message.

## 5. Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Cmd/Ctrl+S` | Save active note to `.md` and re-index `.gph/index.db` |
| `Cmd/Ctrl+F` | Open in-note Find & Replace bar (`Enter` / `Shift+Enter` to jump matches) |
| `Cmd/Ctrl+K` | Focus instant search bar (`↑`/`↓` + `Enter` to open) |
| `Cmd/Ctrl+D` | Open or create today's daily note |
| `Cmd/Ctrl+N` | Open new-note title prompt |
| `Cmd/Ctrl+Z` / `Cmd/Ctrl+Shift+Z` | Undo / Redo |
| `Cmd/Ctrl+A` / `C` / `X` / `V` | Select All, Copy, Cut, Paste |
| `Shift+Arrow` | Extend selection range |
| `Alt/Option+Left/Right` | Move cursor by word |
| `Alt/Option+Backspace` | Delete previous word |
| `Cmd/Ctrl+O` / `Cmd/Ctrl+P` | Open Quick Switcher (fuzzy jump by title/path) |
| `Cmd/Ctrl+B` / `I` / `E` | Wrap selection in **bold**, *italic*, or `` `code` `` |
| `Cmd/Ctrl+/` | Toggle Markdown checkbox (`- [ ]` ↔ `- [x]`) |
| `Cmd/Ctrl+=` / `-` / `0` | Increase, decrease, or reset font size |
| `Cmd/Ctrl+Left` / `Right` | Jump to start / end of line (hold `Shift` to select) |
| `Cmd/Ctrl+Up` / `Down` | Jump to start / end of document (hold `Shift` to select) |
| `Cmd/Ctrl+Backspace` | Delete from cursor to start of line |
| `Cmd/Ctrl+Q` | Save any unsaved changes and quit |
| `↑` / `↓` / `←` / `→` | Move cursor |
| `Home` / `End` | Jump to start/end of line |
| `Enter` / `Backspace` / `Delete` | Insert newline or delete characters/merge lines |
| `Tab` / `Shift+Tab` | Indent / outdent active line or selected lines |
| `Esc` | Dismiss context menu / modal / Find bar, or clear selection |

## 5.1 Desktop Integration (Overhaul Phases 1–4)

- **Native OS Menu Bar:** `Graphene`, `File`, `Edit`, and `View` menus wired to actions including **Export Note as HTML…** (`exports/<note>.html`).
- **Resizable Split Panes:** Drag the `4px` handles beside the left sidebar and right panel; widths persist in `.gph/workspace.json`.
- **Visible Scrollbars:** Thin right-edge scrollbar indicator on the editor pane.
- **Right-Click Context Menus:** Notes (`Open`, `Pin in Split`, `Rename…`, `Duplicate`, `Reveal in Finder`, `Delete Note`) and editor (`Cut`, `Copy`, `Paste`, `Select All`, `Find in Note…`).
- **Drag-and-Drop Images:** Drop `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`, or `.bmp` files onto the editor to copy into `attachments/` and insert `![[attachments/...]]`.
- **Multi-run Syntax Highlighting:** Inline Markdown highlighting + `syntect` fenced code block highlighting directly inside the editor, plus blinking cursor, auto-scroll-to-cursor, auto-pairing, and visual-row `Up`/`Down` on wrapped lines.
- **Richer `LivePreview`:** Non-active lines render styled headings, quotes, tasks, syntax-colored Markdown/code, and compact inline image embeds with exact aspect ratio.

## 5.2 Additional Desktop Polish (`25`–`30`)

- **Reusable `TextInput` Widget (`25`):** All 9 single-line inputs (`Search`, `Find`, `Replace`, `New Note`, `Rename`, `Quick Switcher`, `Command Palette`, `Settings Color`, `Preset Name`) support caret movement, word jumps, `Shift+Arrow` selection, and `Cmd/Ctrl+A/C/X/V` with Unicode/Arabic/emoji safety.
- **Center Split Divider & Draggable Scrollbars (`26`):** Drag the `4px` divider between Editor and Preview (`split_ratio` persisted in `.gph/workspace.json`). All 4 panes (`Editor`, `Preview`, `Left Sidebar`, `Right Panel`) have click-and-drag right-edge scrollbars.
- **Tab/Folder Context Menus & In-App Drag-and-Drop (`27`):** Right-click tabs (`Close Tab`, `Close Other Tabs`, `Pin in Split`, `Reveal in Finder`) or folders (`New Note in Folder`, `Expand / Collapse`). Drag sidebar notes onto folders to move with automatic `[[wiki-link]]` refactoring, and drag tabs to reorder.
- **Selectable Preview & Code Copy (`28`):** Click-and-drag select + `Cmd/Ctrl+C` copy inside Preview headings and paragraphs, plus a one-click **Copy** button on fenced code blocks.
- **Performance & Native Save-As (`29`):** Cached `syntect` fenced-code highlighting, `WrappedLine` reuse between layout & prepaint, OS menu accelerators (`⌘N`, `⌘D`, `⌘S`, `⌘F`, `⌘P`, `⌘Q`), and native Save-As prompt for HTML export.

## 6. Troubleshooting

- **Blank window / boxes with no text (macOS):** Ensure `gph-gpui` was built with `font-kit` enabled on `gpui_platform` (already configured in `Cargo.toml`). Rebuild with `cargo build --release --locked`.
- **Changes made outside `gph-gpui`:** Saving or opening a daily/new note triggers an incremental `Index::sync`. Restarting `gph-gpui` also re-syncs `.gph/index.db` automatically.
- **Switching to `gph-gui` or `gph` CLI/TUI:** Close or save your active note and open the same folder — zero conversion or export is needed.
