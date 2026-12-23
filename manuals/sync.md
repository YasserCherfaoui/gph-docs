# Graphene Sync Guide

Because a Graphene vault is just a folder of plain `.md` files (plus `.gph/` metadata where `.gph/index.db*` is safely rebuildable and gitignored), you can sync across devices with zero vendor lock-in.

## 1. Git (Recommended for Developers)
- Run `gph init` (which creates `.gitignore` ignoring `.gph/index.db*`).
- Commit `.md`, `.canvas`, `templates/`, `attachments/`, and `.gph/config.toml` / `.gph/theme.toml` / `.gph/bookmarks.toml`.
- Pull/push from desktop or CI; every `gph` edition automatically re-indexes changes on disk.

## 2. Syncthing (Best Peer-to-Peer E2EE Option)
- Share the vault folder between devices over Syncthing.
- Add `.gph/index.db*` to `.stignore` so each device maintains its own local SQLite index without conflicts.

## 3. iCloud Drive / Dropbox / Google Drive
- Place your vault folder directly inside your synced cloud directory.
- Graphene's live file watcher (`notify`) picks up incoming edits automatically.

## 4. WebDAV / Self-Hosted
- Use `rclone` or a native WebDAV mount pointing at your vault directory, excluding `.gph/index.db*`.

## Conflict Handling
- Plain `.md` files make conflicts human-readable and mergeable with any standard diff tool.
- Never share `.gph/index.db` directly across simultaneously running instances on different machines — delete it anytime and Graphene rebuilds it from disk.
