# 01 — Vault Core: Tasks

- [ ] Define `VaultConfig` with TOML serialization/deserialization and defaults.
- [ ] Implement `Vault::init`, `Vault::open`, and `Vault::discover`.
- [ ] Implement vault scanning with ignored directory filtering and normalized relative paths.
- [ ] Implement note read/write/create operations with path traversal guards.
- [ ] Implement daily note path resolution and idempotent creation.
- [ ] Add unit tests covering init, discovery, scanning, Unicode/Arabic filenames, and daily notes.
