# 20 — AI Provider Core (Gemini + Ollama): Requirements

- **Phase:** 5 (AI Integration)
- **Repository:** `gph` (`gph-core`), `gph-gui`, `gph-gpui`

## Functional Requirements

1. Provide a single shared AI layer inside `gph-core::ai` behind an optional Cargo feature flag (`ai`) so offline/minimal builds remain lightweight.
2. Define a clean `AiProvider` trait supporting **both Gemini (cloud) and Ollama (local/offline)** from day one.
3. Support per-task provider/model routing (e.g., local Ollama for private proofreading/tagging; Gemini fast model for everyday tasks; Gemini deep model for fact-checking/synthesis).
4. Strictly opt-in: when no provider/key is configured, Graphene performs zero network requests.
5. Resolve Gemini credentials safely outside the vault:
   1. `GEMINI_API_KEY` environment variable.
   2. OS keychain (`keyring` crate).
   3. Global user config (`~/.config/gph/config.toml`) — **never** inside `<vault>/.gph/`.
6. Respect privacy filters: `ignored_dirs`, an `ai_ignore` glob list in `.gph/config.toml`, and per-note frontmatter opt-out (`ai: false`).
7. Support SSE streaming responses and an optional local response cache keyed by content hash + prompt + model.
8. Expose AI status, provider/model selection, `ai_ignore`, and cache controls in Settings across `gph-gui` and `gph-gpui`.
