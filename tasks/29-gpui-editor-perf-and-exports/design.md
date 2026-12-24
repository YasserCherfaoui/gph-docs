# Design — Editor Performance, Export Dialog & Menu Shortcuts (`gph-gpui`)

- Store `syntax_cache: RefCell<Option<(u64, bool, HashMap<usize, Vec<(Range<usize>, u32)>>)>>` keyed by a fast hash of buffer text + `dark_mode`.
- Memoize shaped `WrappedLine` inside `EditorLineElement` when `(text, width, font_size)` match the previous layout pass.
- Register `cx.bind_keys` entries in `src/menu.rs` so macOS renders accelerators (`⌘S`, `⌘F`, `⌘N`, `⌘D`, `⌘P`, `⌘Q`) next to menu items.
- Wire `prompt_for_new_path` for `ExportHtml` using `gph_core::export_note_html`.
