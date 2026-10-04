# 04: Document relationship text in tool descriptions and README

**What to build:** State the canonical relationship-text format in the MCP tool
descriptions and the README, in English.

- `src/armate/mcp/tools.clj`: the `derived_relations`, `shortest_path`, and `all_paths`
  `:description` strings must state the format. `derived_relations` returns
  `A --type--> B` per line; the path tools return chains where a reversed segment reads
  `A <--type-- B`. Replace the illustrative `a->b->c<-d->e` in the path descriptions with
  the canonical notation.
- `README.md`: the tool table rows for `derived_relations`, `shortest_path`, and `all_paths`
  must mention the format so an agent learns it from the docs.

The `CONTEXT.md` **Relationship text** term is added by the spec (already in the working
tree); this ticket only covers the tool descriptions and README.

**Blocked by:** 02, 03

**Status:** done

- [x] `derived_relations` description states the `A --type--> B` line format.
- [x] `shortest_path` / `all_paths` descriptions state the chain format and the reversed
      `A <--type-- B` segment, replacing `a->b->c<-d->e`.
- [x] README tool table reflects the new format for the three tools.
- [x] All docs additions are in English.