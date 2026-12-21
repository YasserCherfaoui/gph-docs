# User Manual — `gph` (CLI & TUI)

## 1. Overview

`gph` is the lightweight terminal interface for **Graphene**, combining scriptable CLI commands with an interactive `ratatui` TUI. It runs offline using plain UTF-8 `.md` files and a local, rebuildable SQLite FTS5 index (`.gph/index.db`).

## 2. Installing / Building from Source

```bash
git clone https://github.com/YasserCherfaoui/gph.git
cd gph
cargo build --release --locked
# Binary is at ./target/release/gph (~3.3 MB on macOS arm64)
```

Optionally copy it onto your `PATH`:

```bash
cp target/release/gph /usr/local/bin/gph
```

## 3. Vault Discovery & Configuration

- `gph` looks for a `.gph/` directory in the current folder or any parent directory.
- Pass `--vault /path/to/vault` before any subcommand (or before launching the TUI) to target a specific vault from anywhere.
- Vault settings live in `<vault>/.gph/config.toml`:

```toml
daily_dir = "daily"
daily_format = "%Y-%m-%d"
ignored_dirs = [".git", ".gph", ".obsidian", "node_modules"]
```

- **Safe to delete `.gph/index.db`:** Your notes are always plain `.md` files. Deleting `.gph/index.db` simply triggers an automatic rebuild on the next command.

## 4. CLI Command Reference

| Command | Description |
| --- | --- |
| `gph` | Launch the interactive TUI (no subcommand) |
| `gph init [PATH]` | Initialize a vault at `PATH` (default: `.`) without touching existing `.md` files |
| `gph new <TITLE> [--folder DIR]` | Create `<TITLE>.md` (or `DIR/<TITLE>.md`, Unicode/Arabic/emoji safe) |
| `gph mv <OLD> <NEW>` | Safely rename or move a note within the vault |
| `gph rm <NOTE>` | Delete a note from the vault and sync the index |
| `gph daily` | Create or open today's daily note (`daily/YYYY-MM-DD.md`) |
| `gph search <QUERY> [--limit N]` | Ranked full-text search via SQLite FTS5 (default limit `20`) |
| `gph links <NOTE>` | Show outgoing `[[wiki-links]]` and incoming backlinks with context snippets |
| `gph tags` | List every `#tag` (frontmatter + inline, nested + Unicode) with note counts |
| `gph export --json` | Emit full vault index metadata (`notes`, `tags`, `links`) as JSON to stdout |
| `gph completions <SHELL>` | Generate completions for `bash`, `zsh`, `fish`, `powershell`, or `elvish` |

### Examples

```bash
gph init ~/Notes
gph --vault ~/Notes new "ملاحظة اليوم 🚀"
gph --vault ~/Notes daily
gph --vault ~/Notes search "architecture"
gph --vault ~/Notes search "العربية"
gph --vault ~/Notes links "Architecture"
gph --vault ~/Notes export --json > vault-index.json
```

## 5. Interactive TUI Guide

Run bare `gph` inside a vault (or `gph --vault ~/Notes`).

### Layout

- **Left Sidebar:** Sorted list of `.md` notes in the vault.
- **Right Top Pane:** Scrollable Markdown viewer and built-in UTF-8 line editor.
- **Right Bottom Pane:** Live backlinks referencing the active note.
- **Status Bar:** Mode indicator, active note status, and quick shortcut hints.

### Modes & Keyboard Shortcuts

| Mode | Key | Action |
| --- | --- | --- |
| Normal | `j` / `k` or `↑` / `↓` | Move selection and open note |
| Normal | `PageUp` / `PageDown` | Scroll long notes |
| Normal | `/` | Open instant search popup |
| Normal | `e` | Enter Edit mode for active note |
| Normal | `n` | Open new note prompt |
| Normal | `d` | Open or create today's daily note |
| Normal | `q` | Quit cleanly (restores terminal) |
| Edit | `Ctrl+S` | Save plain `.md` file & re-index `.gph/index.db` |
| Edit | `Esc` | Return to Normal mode |
| Search | Typing / `Backspace` | Filter results live via FTS5 |
| Search | `↑` / `↓`, `Enter` | Pick and open a result |
| Search | `Esc` | Cancel search |
| New Note | Typing, `Enter` | Create note and open directly in Edit mode |
| Any | `Ctrl+C` | Exit immediately (restores terminal) |

## 6. Markdown Syntax Supported

- **YAML frontmatter** (`title`, `tags` as `[a, b]` or YAML list).
- **`[[wiki-links]]`**, `[[Note|Alias]]`, `[[Note#Heading]]`, `[[folder/note]]`.
- **Inline `#tags`**, including nested `#project/sub` and Unicode tags like `#عربي`.
- Fenced code blocks and inline `` `code` `` are automatically ignored when extracting links and tags.
