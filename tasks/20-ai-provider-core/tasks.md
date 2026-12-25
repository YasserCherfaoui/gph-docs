# 20 — AI Provider Core (Gemini + Ollama): Tasks

- [x] Add optional `ai` Cargo feature to `gph-core` with `reqwest` (`rustls-tls`) and `keyring`.
- [x] Define `AiProvider` trait, request/response structs, and per-task routing config.
- [x] Implement `GeminiClient` (REST, SSE streaming, structured JSON output, grounding toggle).
- [x] Implement `OllamaClient` (generate, stream, embeddings).
- [x] Implement secret lookup (`GEMINI_API_KEY` -> keychain -> global config) and `ContextGuard` (`ai_ignore`, `ai: false`).
- [x] Add content-hash response cache inside `.gph/ai_cache.db` (or cache table).
- [x] Wire AI Settings section in `gph-gui` and `gph-gpui`.
- [x] Add unit tests for config resolution, privacy filtering, and cache hits/misses.
