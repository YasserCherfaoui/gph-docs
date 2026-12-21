# 07 — Tauri Rich-Text Editor: Design

- **Component:** `src/components/Editor.tsx`

## Editor Engine Options

- **TipTap (with Markdown serializer)** or **CodeMirror 6 (with live preview extensions)**.
- Choose the option that preserves plain `.md` round-tripping verbatim with minimal diff churn on unmodified sections.

## RTL & Emoji Handling

- Apply `dir="auto"` at block/paragraph level so mixed Arabic and English notes align naturally without forcing the entire document one direction.
- Use system font stacks including native emoji fallback fonts on macOS, Windows, and Linux.
