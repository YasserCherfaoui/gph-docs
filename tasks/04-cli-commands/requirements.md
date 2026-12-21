# 04 — CLI Commands: Requirements

- **Phase:** 1
- **Repository:** `gph`

## Functional Requirements

Using `clap` v4 (`derive`) and `clap_complete` v4, support:

1. `gph init [path]` — Initialize a vault in `path` (default: current directory).
2. `gph new <title>` — Create a new note and print its path.
3. `gph daily` — Create or open today's daily note and print its path.
4. `gph search <query>` — Search the vault via FTS5 and display matching titles, paths, and snippets.
5. `gph links <note>` — Display outgoing links and incoming backlinks for `<note>`.
6. `gph tags` — List all tags with note counts.
7. `gph export --json` — Export full vault index metadata (notes, tags, links) as JSON to stdout.
8. `gph completions <shell>` — Generate shell completion scripts (`bash`, `zsh`, `fish`, `powershell`, `elvish`).
9. Optional `--vault <path>` global flag allowing commands to run from outside a vault directory.
10. Bare `gph` (no subcommand) launches the interactive TUI (feature `05`).
