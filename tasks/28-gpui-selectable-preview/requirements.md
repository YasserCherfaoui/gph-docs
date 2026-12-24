# Requirements — Selectable & Copyable Preview Text (`gph-gpui`)

## Problem
Rendered Markdown in the Preview pane uses static GPUI `div` elements, so users cannot select and copy paragraphs, headings, or code snippets directly from Preview mode.

## Requirements
1. Allow click-and-drag text selection inside Preview paragraphs, headings, blockquotes, and fenced code blocks.
2. Support `Cmd/Ctrl+C` copying the active Preview selection while keeping clickable `[[wiki-links]]`, task checkboxes, and Mermaid preview buttons working.
3. Preserve RTL Arabic alignment and emoji widths accurately.
