# ADR 005 — Sandboxed Plugin Architecture Evaluation

- **Status:** Proposed
- **Date:** 2026-12-23

## Context
Obsidian's ecosystem thrives on plugins, but embedding Node.js/Electron adds hundreds of megabytes of disk and RAM overhead. Graphene aims to stay under ~15 MB on disk with minimal idle memory.

## Options Considered

| Approach | Binary Impact | Sandbox Safety | Language | Ergonomics |
| --- | --- | --- | --- | --- |
| **CLI / Subprocess Hooks** | `0 KB` | OS-level process | Any | Simple stdin/stdout JSON contract |
| **Lua 5.4 (`mlua`)** | `~0.4 MB` | Good (restricted stdlib) | Lua | Very fast, low memory |
| **WASM (`wasmi`)** | `~0.8–1.5 MB` | Excellent (capability-based) | Rust/TS/Go | Cross-platform deterministic |

## Decision
Start with **CLI/subprocess hooks** (`.gph/plugins/<name>/` speaking JSON over stdin/stdout) for Phase 6 MVP, keeping zero binary bloat. Evaluate `wasmi` once a concrete community plugin use case requires in-process UI hooks.
