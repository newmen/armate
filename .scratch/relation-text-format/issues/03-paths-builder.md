# 03: Route `shortest_path` / `all_paths` through the shared builder

**What to build:** Make `seg-str` / `path-str` (`src/armate/mcp/tools.clj`, lines 71-90)
delegate the actual relationship string to `rel-text` instead of formatting arrows
themselves. `seg-str` keeps choosing forward vs reversed via `ana/path-segment-reversed?`;
`path-str` keeps joining segments and appending the goal label.

Chains must read `Волк --assignment--> Бухает` forward and `Бухает <--flow-- Покупает` on a
reversed segment. The join must leave exactly one space between rendered segments and no
trailing space before the goal name.

**Blocked by:** 01

**Status:** done

- [x] `seg-str` / `path-str` contain no arrow literals; they call `rel-text`.
- [x] Forward segments use `--type-->`; reversed segments use `<--type--`.
- [x] `EXP-SP`, `EXP-SPD`, `EXP-AP`, `EXP-APD`, `EXP-AP-WOLF-BUY` in
      `test/armate/mcp/tools_test.clj` are rewritten to the new notation and pass with exact
      string equality.
- [x] At least one `shortest_path` and one `all_paths` expected string contains a reversed
      (`<--type--`) segment, preserving direction coverage.
- [x] `directed=true` output uses forward arrows only.