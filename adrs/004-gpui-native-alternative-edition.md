# ADR 004: Pure-Rust GPUI Alternative Native Edition (`gph-gpui`)

- **Status:** Accepted (Phase 3)
- **Date:** 2026-12-21

## Context

While Tauri v2 (ADR 003) provides an excellent rich-text and RTL/emoji experience using the OS WebView, some users want a zero-WebView, GPU-accelerated native desktop client with ultra-low idle memory and consistent rendering across platforms.

## Decision

Build `gph-gpui` as a separate repository using standalone **`zed-industries/gpui`**, wired directly to the exact same **`gph-core`** library crate used by `gph` and `gph-gui`.

Both `gph-gui` and `gph-gpui` operate on the exact same plain `.md` vault folder and `.gph/` metadata format with zero migration required.

## Consequences

- **Positive:** Single-binary pure-Rust desktop app with GPU-accelerated rendering, no WebView runtime dependency, and instant startup. Demonstrates the value of the `gph-core` abstraction.
- **Negative:** GPUI's API evolves faster than mature web toolkits, and building a full WYSIWYG rich-text editor with complex bidi/RTL shaping from scratch is significantly heavier than TipTap/CodeMirror.
- **Mitigation:** Focus `gph-gpui` on a crisp, clean, fast Markdown editing experience (syntax-highlighted buffer + live/toggle preview, vault tree, instant search, backlinks panel) while comparing binary size and idle memory against `gph` and `gph-gui` at the end of Phase 3.
