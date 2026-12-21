# 01 — Vault Core: Tasks

- [x] Define `VaultConfig` with TOML serialization/deserialization and defaults.
- [x] Implement `Vault::init`, `Vault::open`, and `Vault::discover`.
- [x] Implement vault scanning with ignored directory filtering and normalized relative paths.
- [x] Implement note read/write/create operations with path traversal guards.
- [x] Implement daily note path resolution and idempotent creation.
- [x] Add unit tests covering init, discovery, scanning, Unicode/Arabic filenames, and daily notes.
