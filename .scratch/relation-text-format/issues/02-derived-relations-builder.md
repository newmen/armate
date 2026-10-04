# 02: Route `derived_relations` through the shared builder

**What to build:** Replace the inline `(str fn' "(" (name (:type rel)) ") -> " tn)` in
`derived_relations` (`src/armate/mcp/tools.clj`, around line 301) with a call to the shared
`rel-text` builder (forward form; derived relations are not traversal-reversed). Each line
must read `Играет в шахматы --access_w--> Наличные`.

While at the call site, resolve each endpoint name once — build an alias→element/name lookup
for the window instead of calling `ana/element-of` twice per output line — so the output is
unchanged but the constant factor drops.

**Blocked by:** 01

**Status:** done

- [x] `derived_relations` calls `rel-text`; no inline arrow/type-parenthesis formatting
      remains in the handler.
- [x] Endpoint names are looked up once per relation (no repeated `ana/element-of` per line).
- [x] `EXP-DERIVED`, `EXP-DER-D1`, `EXP-DER-D3` in `test/armate/mcp/tools_test.clj` are
      rewritten to `NAME --type--> NAME` and their assertions pass.
- [x] `EXP-DER-EMPTY` (the "No derived relations between …" fallback) is unchanged and
      passes.