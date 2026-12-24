# Tasks — Editor Performance, Export Dialog & Menu Shortcuts (`gph-gpui`)

- [ ] Cache `build_fenced_code_runs` keyed by buffer hash + `dark_mode`.
- [ ] Reuse shaped `WrappedLine` between `request_layout` and `prepaint` in `EditorLineElement`.
- [ ] Bind native menu accelerators (`Cmd+S`, `Cmd+F`, `Cmd+N`, `Cmd+D`, `Cmd+P`, `Cmd+Q`) in `src/menu.rs`.
- [ ] Add native Save-As dialog (`prompt_for_new_path`) for HTML export in `app.rs`.
- [ ] Add unit tests for syntax cache invalidation and HTML export output.
