# ADR 006 — Mobile Companion Strategy (iOS & Android)

- **Status:** Proposed
- **Date:** 2026-12-23

## Context
Users want quick capture, daily note access, and vault search on iOS and Android without migrating away from plain `.md` files.

## Options Considered
1. **Tauri v2 Mobile (`gph-gui`):** Reuses the existing React + CodeMirror 6 frontend and `gph-core` Rust backend directly on iOS and Android.
2. **Native SwiftUI / Kotlin wrapping `gph-core` via UniFFI:** Best native feel and smallest memory footprint, higher UI maintenance cost.

## Decision
Prefer **Tauri v2 Mobile** as the first prototype because `gph-gui` and `gph-core` already share the exact command surface, syncable vault layout, and full BiDi Arabic/RTL + emoji IME support via OS WebViews. Revisit UniFFI native shells only if mobile startup/memory requires it.
