# Requirements — Reusable `TextInput` Widget (`gph-gpui`)

## Problem
Small inputs in `gph-gpui` (`Search`, `FindQuery`, `FindReplace`, `NewNote`, `RenameNote`, `QuickSwitcher`, `CommandPalette`, `SettingsColor`, `SettingsPresetName`) currently push/pop characters via manual `FocusArea` branches in `src/app.rs` with no cursor, selection, arrow navigation, or clipboard support.

## Requirements
1. Provide a reusable `TextInputState` + renderer in `src/widgets.rs` (or `src/text_input.rs`).
2. Support caret position, left/right/home/end movement, word jump, selection (`Shift+Arrow`, `Cmd/Ctrl+A`), and clipboard (`Cmd/Ctrl+C/X/V`).
3. Support placeholder text, focus ring styling from `ThemeConfig`, and optional single-line masking/filtering (e.g. hex color).
4. Migrate all existing `FocusArea` text inputs to use `TextInputState` without regressing any existing keyboard shortcuts.
