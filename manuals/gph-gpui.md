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

- **Left Sidebar:**
  - **Daily** — Open or create today's daily note (`daily/YYYY-MM-DD.md`).
  - **+ New** — Show the inline new-note title prompt (`Enter` to create).
  - **Search (`Cmd/Ctrl+K`)** — Click or press `Cmd/Ctrl+K`, then type to search via `gph-core` SQLite FTS5. Press `Enter` to open the top hit, or `Esc` to return to the editor.
  - **Notes / Results List** — Click any note to open it.
  - **Tags** — Displays the vault's top tags and note counts.
- **Center Pane:**
  - Top bar shows the active note path (`●` when modified), **Preview / Edit** toggle, and **Save** button.
  - Built-in UTF-8 line-oriented editor (`EditorBuffer`) with char-index cursor tracking (safe for Arabic/RTL and emoji codepoints).
- **Right Panel:**
  - **Backlinks** — Click any incoming note to navigate directly.
  - **Outgoing** — Click any `[[wiki-link]]` to open the target note (or create it if unresolved).
- **Status Bar:** Shows the latest action, save status, or error message.

## 5. Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Cmd/Ctrl+S` | Save active note to `.md` and re-index `.gph/index.db` |
| `Cmd/Ctrl+K` | Focus instant search bar |
| `Cmd/Ctrl+D` | Open or create today's daily note |
| `Cmd/Ctrl+N` | Open new-note title prompt |
| `↑` / `↓` / `←` / `→` | Move cursor |
| `Home` / `End` | Jump to start/end of line |
| `Enter` / `Backspace` / `Delete` | Insert newline or delete characters/merge lines |
| `Tab` | Insert 2 spaces |
| `Esc` | Cancel Search / New Note input and return to editor |

## 6. Troubleshooting

- **Blank window / boxes with no text (macOS):** Ensure `gph-gpui` was built with `font-kit` enabled on `gpui_platform` (already configured in `Cargo.toml`). Rebuild with `cargo build --release --locked`.
- **Changes made outside `gph-gpui`:** Saving or opening a daily/new note triggers an incremental `Index::sync`. Restarting `gph-gpui` also re-syncs `.gph/index.db` automatically.
- **Switching to `gph-gui` or `gph` CLI/TUI:** Close or save your active note and open the same folder — zero conversion or export is needed.
