# Design — Reusable `TextInput` Widget (`gph-gpui`)

- Add `src/text_input.rs` containing `TextInputState { value, cursor, anchor, placeholder }` with pure Rust editing methods (`insert_str`, `backspace`, `delete`, `move_left/right/home/end`, `select_all`, `selected_text`, `cut_selection`, `clear`).
- Render using the active `Palette` focus ring and a thin caret bar between `before` and `after` slices (plus selection highlight when `anchor != cursor`).
- Route `on_key_down` in `src/app.rs` through a single helper `handle_text_input_key(&mut state, ks, cx)`.
- Cover Unicode/Arabic/emoji cursor & selection behavior with unit tests.
