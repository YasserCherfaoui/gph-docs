# ADR 003: Tauri v2 + Rich-Text Editor for Desktop GUI v1 (`gph-gui`)

- **Status:** Accepted (Phase 2)
- **Date:** 2026-12-21

## Context

Users who prefer a graphical desktop app expect a polished, low-latency writing experience with live Markdown formatting, bidirectional Arabic/RTL rendering, crisp emoji support, and familiar keyboard shortcuts. Electron ships a full Chromium bundle (~100–200 MB) and high idle RAM, whereas Tauri v2 leverages the OS native WebView and hosts a Rust backend natively.

## Decision

Build `gph-gui` as a separate repository using:
- **Shell & Backend:** Tauri v2 (`2.13.x`) directly embedding `gph-core` behind typed Tauri IPC commands.
- **Frontend:** React + Vite + TypeScript.
- **Editor:** A built-in rich-text Markdown editor (TipTap or CodeMirror 6 with live preview) that reads and writes **plain `.md` files** directly through `gph-core`.
- **Internationalization & Text:** First-class Arabic/RTL (`dir="auto"` / per-block bidi handling) and native emoji rendering via the OS WebView text stack.

## Consequences

- **Positive:** Mature, battle-tested Unicode/bidi/RTL/IME and emoji rendering out of the box. Much smaller binary and memory footprint than Electron. Direct Rust reuse via `gph-core`.
- **Negative:** Relies on OS WebView engines (WKWebView on macOS, WebView2 on Windows, WebKitGTK on Linux), which can have minor rendering differences across platforms.
- **Mitigation:** Keep frontend styling standard and verify core editing flows across platforms. Provide `gph-gpui` (ADR 004) as a pure-Rust zero-WebView alternative.
