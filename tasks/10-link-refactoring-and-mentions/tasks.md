# 10 — Link Refactoring, Unlinked Mentions & Anchors: Tasks

- [x] Implement code-block-aware `[[wiki-link]]` rewriter in `gph-core`.
- [x] Trigger link refactoring automatically on `Vault::rename_note` (with optional `dry_run`).
- [x] Add heading (`#Heading`) and block (`#^id`) anchor parsing to `gph-core`.
- [x] Add `unlinked_mentions()` query and one-click linkify helper in `gph-core`.
- [x] Expose link-refactor summary and unlinked mentions panel in `gph`, `gph-gui` (backend commands), and `gph-gpui`.
- [x] Add unit tests covering aliases, nested folders, code blocks, and Unicode/Arabic titles.
