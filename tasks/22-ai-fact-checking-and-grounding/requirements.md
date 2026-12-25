# 22 — AI Fact-Checking, Grounding & Consistency: Requirements

- **Phase:** 5 (AI Integration)
- **Repository:** `gph` (`gph-core`), `gph-gui`, `gph-gpui`

## Functional Requirements

1. **Claim Verification (Google Search Grounding):** Verify highlighted claims or a full note using Gemini's built-in Google Search grounding, returning:
   - Verdict: `Supported`, `Partially Supported`, `Disputed`, or `Insufficient Evidence`.
   - Concise explanation.
   - Real, grounded source URLs (never fabricated links).
2. **One-Click Citation Insertion:** Insert verified sources cleanly as Markdown footnotes (`[^1]`), inline links, or a `## Sources` section.
3. **Optional Save-Time Claim Flagging:** Allow users to opt in (via Settings) to debounced, non-blocking save-time scanning that flags questionable or unverified claims without interrupting writing.
4. **Vault-Internal Contradiction & Duplicate Check:** Pull related notes from the user's own vault via FTS5 and flag statements that contradict, repeat, or supersede older notes.
5. **Staleness Radar:** Detect time-sensitive claims (dates, prices, library versions, APIs) in older notes that may need re-verification.
6. Provide CLI command: `gph verify <note> [--citations]`.
