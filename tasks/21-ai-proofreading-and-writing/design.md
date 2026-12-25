# 21 — AI Proofreading, Writing & Translation: Design

- **Module:** `gph_core::ai::writing`

## Structured Output Schema

```json
{
  "edits": [
    {
      "original": "exact snippet",
      "replacement": "suggested fix",
      "reason": "short explanation"
    }
  ]
}
```

## Guardrails

- Protect fenced code blocks, inline code, YAML frontmatter, and `[[wiki-links]]` before dispatching translation/proofreading requests (or restore them deterministically if altered).
- Load `<vault>/.gph/style.md` when present and inject as system instructions.
- Apply accepted edits cleanly against the active editor buffer so undo (`Cmd/Ctrl+Z`) always reverts them.
