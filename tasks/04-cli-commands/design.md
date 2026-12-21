# 04 — CLI Commands: Design

- **Module:** `src/cli.rs` and `src/main.rs`

## Command Surface

```text
gph [--vault <PATH>] <COMMAND>
  init [PATH]
  new <TITLE>
  daily
  search <QUERY> [--limit <N>]
  links <NOTE>
  tags
  export --json
  completions <SHELL>
```

## Error Handling & Output

- Use `anyhow::Result` with user-friendly contextual error messages.
- Keep stdout clean and machine-readable for `export --json` and `completions <shell>`.
- Return non-zero exit codes on invalid vault paths, missing notes, or I/O errors.
