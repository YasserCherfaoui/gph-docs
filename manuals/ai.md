# AI Guide — Graphene (`gph`, `gph-gui`, `gph-gpui`)

AI features are **strictly opt-in** and disabled by default (`default_provider = "none"`). When disabled, Graphene performs **zero network requests**.

## 1. Providers & Configuration

Global configuration lives **outside** your vault at `~/.config/gph/config.toml` (never inside `<vault>/.gph/`):

```toml
[ai]
default_provider = "gemini" # "none" | "gemini" | "ollama"
gemini_fast_model = "gemini-2.5-flash"
gemini_deep_model = "gemini-2.5-pro"
ollama_base_url = "http://localhost:11434"
ollama_model = "llama3.2"
cache_enabled = true
grounding_default = false
ai_ignore = ["private/**", "secrets/**"]
```

### Gemini API Key Resolution Order
1. `GEMINI_API_KEY` environment variable
2. OS keychain (`keyring`, service `gph-graphene`, user `gemini-api-key`)
3. Fallback field `gemini_api_key` in `~/.config/gph/config.toml`

> In `gph-gui`, the API key is resolved strictly in Rust and **never** enters the WebView/JavaScript context.

## 2. Privacy Guardrails

Every AI command runs through `ContextGuard`:
- Respects `ignored_dirs` from `.gph/config.toml`
- Respects `ai_ignore` glob patterns
- Respects per-note frontmatter opt-out: `ai: false`

Local caches are stored separately inside your vault:
- `.gph/ai_cache.db` — content-hash response cache (clearable in Settings)
- `.gph/vectors.db` — optional `##`-heading embedding sidecar (safe to delete anytime)

## 3. CLI Commands (`cargo build --features ai`)

The `gph` CLI stays minimal by default; build with `--features ai` to enable:

```bash
gph proofread notes/draft.md --diff      # Structured edits (- / + / reason)
gph proofread notes/draft.md --apply     # Apply suggested edits
gph verify notes/research.md --citations # Fact-check + append ## Sources
gph mermaid "Auth login flow" --dialect flowchart
gph ask "How do we handle link refactoring?"
gph links-suggest notes/draft.md
gph digest --days 7
```

## 4. Desktop Editions (`gph-gui` & `gph-gpui`)

- **Settings → AI Provider (Opt-In):** Switch between `Disabled`, `Gemini`, and `Ollama (Local)`, configure Ollama URL / grounding toggle, view key status, and clear `.gph/ai_cache.db`.
- **Right Panel → AI Tools:**
  - **Proofread:** Undo-safe **Accept / Reject** diff cards
  - **Verify:** Color-coded verdict cards + one-click **Insert Sources**
  - **Diagram:** Generates Mermaid fenced blocks (with self-healing single-retry parse validation in `gph-gpui`)
  - **Ask Vault** (`gph-gui`): FTS5-grounded RAG answers with clickable `[[wiki-links]]`
  - **Digest:** 7-day summary of `daily/*.md` + unfinished `- [ ]` tasks with **Insert Digest**

## 5. Personal Style Guide & Custom Prompts

- Optional `<vault>/.gph/style.md` is automatically appended to proofreading and translation prompts.
- Optional `<vault>/.gph/prompts/*.md` stores reusable custom prompt templates.
