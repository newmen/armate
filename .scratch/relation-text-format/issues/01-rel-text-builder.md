# 01: Add the `rel-text` relationship-text builder in `armate.mcp.analytics`

**What to build:** A single public, pure function in `src/armate/mcp/analytics.clj` that
renders one relationship as canonical relationship text:

- forward: `Element_A --type--> Element_B`
- reverse: `Element_A <--type-- Element_B`

It takes the two endpoint labels (already disambiguated by `label-map`), the relationship
type keyword, and a reversed? flag, and returns the one-line string. The type renders as its
bare name (`access_w`, `assignment`). It has no registry or server dependency and performs no
I/O. It is the only place the arrow literals (`--`, `-->`, `<--`, `--`) live.

**Blocked by:** None (can start immediately)

**Status:** done

- [x] `rel-text` is public in `armate.mcp.analytics`, with a docstring describing forward vs
      reverse rendering and the endpoint/type/reversed? inputs.
- [x] Forward rendering yields `A --type--> B`; reverse yields `A <--type-- B`.
- [x] A direct unit test in `test/armate/mcp/analytics_test.clj` asserts both exact strings.
- [x] No other format literals for relationship text are introduced by this ticket.