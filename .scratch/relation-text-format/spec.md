# Spec: One relationship-text format for non-PlantUML MCP tools

**Feature slug:** `relation-text-format`

**Status:** `done`

Every MCP tool that returns a relationship (or a path of relationships) as plain text must
render it through one shared builder, in the canonical **relationship text** form
`Element_A --type--> Element_B`. Today three handlers each build their own relationship
string with two different, partly lossy arrow conventions; `derived_relations` cannot even
express a relationship traversed against its direction. PlantUML output is explicitly out of
scope: the PlantUML tools keep rendering through the existing `Rel_*` builder.

## Problem Statement

The non-PlantUML MCP tools disagree on how they print a relationship:

- `derived_relations` prints `Волк(assignment) -> Проигрывает` (type in parentheses, a bare
  `->`), and has no way to show a relation whose direction runs opposite to the traversal.
- `shortest_path` / `all_paths` print `Волк -(assignment)-> Бухает` and `Бухает <-(flow)-
  Покупает`, a third convention that is direction-aware but stylistically inconsistent with
  the derived-relations line.

There is no single function that knows how to render a relationship as text. Each site
duplicates the work, the two conventions can drift, and an agent consuming the MCP output
sees a different notation for the same concept depending on which tool it called.

## Solution

Introduce one pure builder — **relationship text** — and route every non-PlantUML
relationship/path through it. The canonical form is:

- forward (traversed along the relationship's intended direction):
  `Element_A --type--> Element_B`
- reverse (a path traverses the relationship against its intended direction):
  `Element_A <--type-- Element_B`

The builder lives in `armate.mcp.analytics` (the pure analytics namespace that already owns
`label-map`, `element-of`, `path-segment-reversed?`), takes names/labels plus a relationship
type and a reversed? flag, and returns the one-line string. `derived_relations`,
`shortest_path`, and `all_paths` all call it. PlantUML tools (`render_view`, `merge_views`,
`related_elements`) are untouched and keep `viz/combiner/get-relation`.

The change is a hard replacement: no opt-in format parameter, no dual output. Tool
descriptions and the README are updated to state the format; `CONTEXT.md` gains the
**Relationship text** term.

## User Stories

1. As an MCP user, I want `derived_relations` lines to read
   `Играет в шахматы --access_w--> Наличные`, so that the relationship type sits on the arrow
   and the format matches the path tools.
2. As an MCP user, I want `shortest_path` / `all_paths` chains to read
   `Волк --assignment--> Бухает` and, when a path walks an edge backwards,
   `Бухает <--flow-- Покупает`, so that traversal direction stays visible in one consistent
   notation.
3. As an MCP user, I want every tool that returns a relationship as plain text to use the
   exact same notation, so that I can parse one format across the whole API.
4. As an MCP user, I want a relationship traversed against its direction to be represented
   (mirrored arrow), not silently printed as forward, so that the undirected path output
   does not lie about direction.
5. As an MCP user, I want PlantUML-producing tools (`render_view`, `merge_views`,
   `related_elements`) to keep their current output, so that generated diagrams are
   unaffected.
6. As an MCP user, I want the change to be a clean break (no format flag), so that tool
   output is unambiguous and documented once.
7. As a developer, I want exactly one function that renders a relationship as text, so that
   the notation cannot drift between handlers.
8. As a developer, I want that function pure and in `armate.mcp.analytics`, so that it is
   unit-testable without a registry or server.
9. As a developer, I want path rendering (`seg-str` / `path-str`) to delegate to the shared
   builder rather than format arrows itself, so that paths and single relations share one
   source of truth.
10. As a developer, I want the removal of the two ad-hoc formats covered by tests, so that a
    regression back to `A(type) -> B` or `A -(type)-> B` fails loudly.
11. As a developer, I want the tool descriptions and README to state the canonical format, so
    that agents and maintainers learn it from the docs.
12. As a maintainer, I want `CONTEXT.md` to define **Relationship text** as distinct from
    PlantUML rendering, so that the domain language names the concept.

## Implementation Decisions

- **The single builder is a new public function in `armate.mcp.analytics`**, e.g.
  `rel-text` — pure, side-effect-free, no registry dependency. It takes the two endpoint
  labels (already disambiguated by `label-map`) and a relationship type keyword, plus a
  `reversed?` flag, and returns the line. The type is rendered as the bare keyword name
  (`access_w`, `assignment`), not wrapped in parentheses or prefixed by `Rel_`.
- **Canonical notation:** forward `" --" type "--> "`, reverse `" <--" type "-- "`. This is
  the contract; the exact argument shape of `rel-text` is an implementation detail, but it
  must be the only place these literals live.
- **`derived_relations` calls the builder.** It currently builds
  `(str fn' "(" (type) ") -> " tn)` inline; replace with `rel-text` forward (derived
  relations have no traversal reversal). While there, look up each endpoint name once (an
  alias→element pass) instead of calling `ana/element-of` twice per line — same output,
  smaller constant factor.
- **`seg-str` / `path-str` call the builder.** `seg-str` keeps deciding forward vs reversed
  via `ana/path-segment-reversed?` but delegates the string to `rel-text`; `path-str`
  keeps joining segments and appending the final label.
- **Paths concatenate rendered segments.** Because the new arrow carries the connecting
  spaces, the path join must remain exactly one space between segments and no trailing space
  before the goal name. Verify against `EXP-SP`, `EXP-AP`, `EXP-APD`, `EXP-AP-WOLF-BUY`.
- **`relation_views` is out of scope.** It lists relationship *types* and their view sets
  (`assignment: {Процесс}`), not a `from → to` relationship, so it has no relationship text.
- **PlantUML untouched.** `viz/combiner/get-relation` and the `Rel_*` builders, plus all
  three PlantUML tools, are not changed.
- **No format parameter.** The notation is fixed; the old `-(type)->` / `(type) ->` forms
  are removed outright.
- **Docs language:** English (per project convention). Update the `derived_relations`,
  `shortest_path`, and `all_paths` tool descriptions and the README tool table to state the
  format, and add **Relationship text** to `CONTEXT.md`.
- **No ADR.** The decision is easily reversible and not surprising once documented; a
  glossary term plus the spec suffice.

## Testing Decisions

- **Test the builder directly** in `test/armate/mcp/analytics_test.clj`: forward and reverse
  rendering of a known type (assert the exact strings), so the notation has one focused unit
  test independent of any tool.
- **Test tool output externally** in `test/armate/mcp/tools_test.clj`: the existing
  `EXP-DERIVED`, `EXP-DER-EMPTY`, `EXP-DER-D1`, `EXP-DER-D3`, `EXP-SP`, `EXP-SPD`,
  `EXP-AP`, `EXP-APD`, `EXP-AP-WOLF-BUY` constants are rewritten to the new notation and the
  existing `is (= ...)` assertions stay in place. This is the regression net: it fails if any
  handler drifts back to an ad-hoc format.
- **Direction coverage is preserved:** at least one `shortest_path` and one `all_paths`
  expected string must contain a reverse segment (`<--type--`), preserving the coverage that
  issue 10 of the mcp-server spec established for `<-`.
- **PlantUML no-change:** the existing PlantUML snapshot assertion (`EXP-RELATED` /
  `render-view-does-not-mark-related-elements`) must stay green unchanged, proving PlantUML
  output is untouched.
- **Prior art:** `tools_test.clj` `txt`/`ok?` helpers and the constant-per-scenario style;
  `analytics_test.clj` for the pure-function unit test.

## Out of Scope

- Any change to PlantUML output or the `viz` renderer.
- `relation_views` output (it emits types + view sets, not relationship text).
- A configurable or dual output format, backward-compatible aliases, or a migration flag.
- Changing which relationships a tool returns; only their textual representation changes.
- The `.scratch/mcp-server/issues/09,10` historical specs and their recorded formats (archive,
  not updated).

## Further Notes

- Inventory of sites building relationship text (no shared helper today):
  `tools.clj:71-79` (`seg-str`/`path-str`), `tools.clj:298-301` (`derived_relations`,
  inline). PlantUML-adjacent only: `tools.clj:264-267` (`relation_views`).
- The path test constants are large and format-precise (`EXP-AP` has 22 chains,
  `EXP-AP-WOLF-BUY` has 24); rewriting them is mechanical but must be done carefully —
  a single stray space will fail the exact-match assertions.
- Domain vocabulary follows `CONTEXT.md`; the new term **Relationship text** is the seam
  between the pure builder and the PlantUML renderer.