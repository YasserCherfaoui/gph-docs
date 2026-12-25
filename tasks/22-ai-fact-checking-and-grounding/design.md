# 22 — AI Fact-Checking, Grounding & Consistency: Design

- **Module:** `gph_core::ai::verify`

## Key Types

- `ClaimVerdict`: `Supported | PartiallySupported | Disputed | InsufficientEvidence`
- `GroundedSource`: `{ title: String, url: String }`
- `ClaimReport`: `{ claim: String, verdict: ClaimVerdict, explanation: String, sources: Vec<GroundedSource> }`

## Provider Behavior

- **Gemini:** Enables Google Search grounding tool and maps returned grounding metadata directly into `GroundedSource` entries.
- **Ollama (local):** Supports vault-internal contradiction/duplicate checks and staleness detection offline; clearly indicates when web grounding requires Gemini.

## Save-Time Hook

- Off by default; when enabled in Settings, runs debounced after auto-save and displays subtle badge/gutter indicators linking to the verification panel.
