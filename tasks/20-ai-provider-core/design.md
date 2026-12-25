# 20 — AI Provider Core (Gemini + Ollama): Design

- **Module:** `gph_core::ai` (feature-gated with `ai`)

## Key Types

- `AiProvider` trait: `generate(req) -> Result<AiResponse>`, `stream(req) -> Result<AiStream>`, `embed(texts) -> Result<Vec<Vec<f32>>>`.
- `GeminiClient`: REST + SSE (`streamGenerateContent?alt=sse`) using `reqwest` with `rustls-tls` (no OpenSSL dependency across CI targets). Supports structured JSON schemas and Google Search grounding toggle.
- `OllamaClient`: Calls local Ollama HTTP API (`http://localhost:11434` configurable).
- `AiConfig` (global `~/.config/gph/config.toml`): default provider, per-task routing table, fast/deep model names, Ollama base URL, cache toggle.
- `ContextGuard`: Strips `ignored_dirs`, `ai_ignore` globs, and notes with `ai: false` before any prompt leaves the machine.

## UI Integration

- `gph-gui`: Thin Tauri IPC commands (`ai_ask`, `ai_transform`, `ai_status`); API key never enters the WebView/JS context.
- `gph-gpui`: Calls `gph_core::ai` asynchronously via `cx.spawn(...)`.
