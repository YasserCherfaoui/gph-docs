# 10 — Link Refactoring, Unlinked Mentions & Anchors: Design

- **Module:** `crates/gph-core/src/links.rs`, `crates/gph-core/src/vault.rs`, `crates/gph-core/src/index.rs`

## Architecture

- Add `Vault::refactor_links(old_target, new_target, dry_run) -> RefactorReport` scanning `.md` files safely while skipping fenced code blocks and YAML frontmatter.
- Extend `Index` with `unlinked_mentions(note_path) -> Vec<MentionHit>` backed by FTS5 phrase queries filtered against existing `links` table entries.
- Extend link parser to split `target#heading` and `target#^block-id` into structured fields while preserving backward compatibility with plain `[[target]]`.
- Wire rename refactoring automatically into `gph mv`, `gph-gui` rename dialog, and `gph-gpui` rename flow.
