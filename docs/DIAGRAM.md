# Diagram architecture

This document describes how a diagram is represented inside D2: the sequence of data
structures that a `.d2` file passes through, what each one is responsible for, and which
stage is allowed to mutate what.

The companion document [LAYOUT.md](./LAYOUT.md) describes the interface between these
representations and the layout engines.

<!-- toc -->

- [The pipeline](#the-pipeline)
- [Stage 1: AST (`d2ast`)](#stage-1-ast-d2ast)
- [Stage 2: IR (`d2ir`)](#stage-2-ir-d2ir)
- [Stage 3: the graph (`d2graph`)](#stage-3-the-graph-d2graph)
  - [`Graph`](#graph)
  - [`Object`](#object)
  - [`Edge`](#edge)
  - [`Attributes` and `Style`](#attributes-and-style)
  - [How attributes are validated and assigned](#how-attributes-are-validated-and-assigned)
  - [Geometry](#geometry)
  - [Sizing: what happens before layout](#sizing-what-happens-before-layout)
  - [Special diagram markers](#special-diagram-markers)
  - [Serialization](#serialization)
- [Stage 4: layout](#stage-4-layout)
- [Stage 5: the render model (`d2target`)](#stage-5-the-render-model-d2target)
- [Boards: layers, scenarios, steps](#boards-layers-scenarios-steps)
- [Renderers and other consumers](#renderers-and-other-consumers)
- [Coordinate system and invariants](#coordinate-system-and-invariants)
- [Who mutates what](#who-mutates-what)

## The pipeline

```
   .d2 text
      │  d2parser.Parse
      ▼
   d2ast.Map ─────────────────── syntax tree, positions, comments
      │  d2ir.Compile
      ▼
   d2ir.Map ──────────────────── resolved values: imports, vars, globs, board tree
      │  d2compiler.compileIR
      ▼
   d2graph.Graph ─────────────── objects + edges + attributes  (no geometry yet)
      │  g.SetDimensions        → boxes sized from measured text
      │  d2layouts.LayoutNested → boxes positioned, edges routed
      ▼
   d2graph.Graph (laid out) ──── every Object has TopLeft/Width/Height,
      │                          every Edge has a Route
      │  d2exporter.Export
      ▼
   d2target.Diagram ──────────── flat, serializable, renderer-facing model
      │
      ├─ d2svg.Render / RenderMultiboard → SVG
      ├─ d2ascii                          → text
      └─ lib/png, lib/pdf, lib/pptx, lib/xgif (via SVG)
```

The whole pipeline for a single input is driven by `d2lib.Compile`
(`d2lib/d2.go:59`), which calls `d2compiler.Compile`, applies config/defaults, and then
recurses through the board tree in `compile` (`d2lib/d2.go:97`).

Two representations matter most:

- **`d2graph.Graph`** — the _working_ model. It is a mutable pointer graph with parent,
  child, and endpoint pointers. This is what layout engines see and modify.
- **`d2target.Diagram`** — the _finished_ model. It is flat (slices of `Shape` and
  `Connection`), fully resolved (colors, fonts, absolute coordinates, label positions as
  concrete strings/points), JSON-serializable, and contains no pointers back into the
  graph. Renderers only ever see this.

## Stage 1: AST (`d2ast`)

`d2parser.Parse` produces a `*d2ast.Map`: a faithful syntax tree with source ranges,
comments, and unresolved keys. It is the representation used by `d2format` (formatting),
`d2lsp`/`d2oracle` (editing D2 source programmatically), and it is retained on the graph
as `Graph.AST` and `Graph.BaseAST` so that later stages can report errors against source
positions and so that `d2oracle` can round-trip edits.

## Stage 2: IR (`d2ir`)

`d2ir.Compile` (`d2ir/d2ir.go`) evaluates the AST into a tree of resolved values: imports
are inlined, `vars` substituted, globs expanded, inheritance between boards applied. The
IR knows about fields and edges but nothing about geometry or rendering.

The IR is also where the **board tree** is established — `layers`, `scenarios`, and
`steps` become separate sub-maps, each of which becomes its own `d2graph.Graph`.

## Stage 3: the graph (`d2graph`)

`d2compiler.compileIR` walks the IR and builds the graph, validating keywords and
reporting errors with AST ranges (see
[How attributes are validated and assigned](#how-attributes-are-validated-and-assigned)).
After this stage the diagram has a full logical structure, but every box is still at
position `nil` with zero size.

### `Graph`

`d2graph/d2graph.go:39`

```go
type Graph struct {
    FS     fs.FS
    Parent *Graph          // parent board
    Name   string
    IsFolderOnly bool
    AST     *d2ast.Map
    BaseAST *d2ast.Map

    Root    *Object        // synthetic container; not a rendered shape
    Legend  *Legend
    Edges   []*Edge
    Objects []*Object      // flat list of every object except Root

    Layers    []*Graph     // board tree
    Scenarios []*Graph
    Steps     []*Graph

    Theme *d2themes.Theme
    RootLevel int          // nesting depth when this graph was extracted from another
    Data map[string]interface{}
}
```

Key properties:

- `Objects` is a **flat** slice of every object in the board, in AST order
  (`SortObjectsByAST`). The tree structure lives in parallel on each object via
  `Parent`/`Children`/`ChildrenArray`. Both views must stay consistent — code that moves
  an object between containers has to update the slice _and_ the pointers (see
  `d2layouts.ExtractSubgraph`/`InjectNested`).
- `Root` is a synthetic object. It is never rendered as a shape, but it carries the
  board's `Direction`, label, and — after layout — the board's overall box. When a nested
  diagram is extracted for layout, the container being extracted becomes the new graph's
  `Root.Attributes` donor (`d2layouts/d2layouts.go:375`).
- `RootLevel` records how deep this graph sat in its parent graph, so `Object.Level()`
  still returns a globally meaningful nesting level for extracted subgraphs
  (`d2graph/d2graph.go:608`). Nesting level affects, e.g., theme rules that key off
  container depth.
- `Data` is a free-form bag populated from `vars.d2-config` and is the only channel by
  which a user can pass arbitrary configuration through to an external layout plugin
  (plugins receive a serialized graph, not the AST).

### `Object`

`d2graph/d2graph.go:165`

```go
type Object struct {
    Graph  *Graph
    Parent *Object

    ID     string   // as written in D2 syntax, joinable with "."
    IDVal  string   // the actual unescaped value
    Map    *d2ast.Map
    References []Reference

    *geo.Box                 // TopLeft, Width, Height — filled in by layout
    LabelPosition *string    // resolved label.Position, e.g. "INSIDE_MIDDLE_CENTER"
    IconPosition  *string
    ContentAspectRatio *float64

    Class    *d2target.Class
    SQLTable *d2target.SQLTable

    Children      map[string]*Object   // lowercased ID → child
    ChildrenArray []*Object            // ordered children

    Attributes
    ZIndex int
}
```

Identity is by pointer _within_ a stage, but by **`AbsID()`** across stage boundaries.
`AbsID` is the dotted absolute path (`d2graph/d2graph.go:647`). Anything that survives a
serialization round-trip (external layout plugins) or a layout call that replaces object
pointers must re-resolve by `AbsID` — `d2layouts.LayoutNested` does exactly this after
every `coreLayout` call (`d2layouts/d2layouts.go:279`).

Note the two child collections: `Children` (case-insensitive lookup) and `ChildrenArray`
(declaration order). Order is meaningful — grid layout places cells in declaration order,
and ELK is configured with `considerModelOrder`, so shuffling `ChildrenArray` changes the
rendered result. `d2layouts.SaveOrder`/`SaveChildrenOrder` exist to restore order after
extraction and re-injection scramble it (`d2layouts/d2layouts.go:40`).

### `Edge`

`d2graph/d2graph.go:1207`

```go
type Edge struct {
    Index int

    SrcTableColumnIndex *int   // sql_table column-level connections
    DstTableColumnIndex *int

    LabelPosition   *string
    LabelPercentage *float64

    IsCurve bool
    Route   []*geo.Point       // filled in by layout / routing

    Src *Object
    SrcArrow bool
    SrcArrowhead *Attributes
    Dst *Object
    DstArrow bool
    DstArrowhead *Attributes

    References []EdgeReference
    Attributes
    ZIndex int
}
```

`Route` is a polyline in absolute board coordinates. If `IsCurve` is set the points are
control points of a cubic path (dagre emits these; see `d2layouts/d2dagrelayout/layout.go`
where the polyline is converted into a curve), otherwise they are straight segments.
Routes always start and end **on the border of the endpoint shapes** — the helper
`Edge.TraceToShape` (`d2graph/layout.go:414`) trims a raw route to the actual shape
outline, taking outside labels, outside icons, and 3D/multiple offsets into account.

`Edge.AbsID()` includes the endpoint IDs, the arrow direction, and the index, so parallel
edges between the same pair remain distinguishable across serialization.

### `Attributes` and `Style`

`Attributes` (`d2graph/d2graph.go:196`) is embedded in both `Object` and `Edge` and holds
everything a user can write in D2: `Label`, `LabelDimensions`, `Style`, `Icon`, `Tooltip`,
`Link`, `WidthAttr`/`HeightAttr`, `Top`/`Left`, `NearKey`, `Shape`, `Direction`,
`Constraint`, grid keywords (`GridRows`, `GridColumns`, `GridGap`, `VerticalGap`,
`HorizontalGap`), label/icon/tooltip position keywords, and CSS `Classes`.

Every value is a `Scalar` that keeps a pointer back to its `d2ast.Key`, which is how later
stages produce source-located errors and how grid layout decides whether `rows` or
`columns` was written first (`d2layouts/d2grid/grid_diagram.go`).

Note the distinction that trips people up:

| Field                                  | Meaning                                                                 |
| -------------------------------------- | ----------------------------------------------------------------------- |
| `Attributes.LabelPosition` (`*Scalar`) | what the _user wrote_ (`label.near`)                                    |
| `Object.LabelPosition` (`*string`)     | the _resolved_ position, set by `SetDimensions` or by the layout engine |

The same split applies to `IconPosition`, and to `WidthAttr`/`HeightAttr` versus the
`geo.Box` `Width`/`Height`.

### How attributes are validated and assigned

Attributes are validated and moved into `Attributes` fields during **compile** — after the
IR is fully resolved, and before anything geometric exists. By the time `SetDimensions` or
a layout engine sees an object, every attribute has already been parsed, range-checked,
and assigned.

Validation is spread over four packages, each with a distinct job:

| Package                     | Validates                                                                      |
| --------------------------- | ------------------------------------------------------------------------------ |
| `d2parser`                  | syntax only                                                                    |
| `d2ir`                      | structural keyword rules — where a keyword may appear                          |
| `d2compiler`                | **values**, and assignment into `Attributes` fields                            |
| `d2plugin` (CLI/tests only) | engine capability — see [LAYOUT.md § Feature flags](./LAYOUT.md#feature-flags) |

**What counts as an attribute** is decided by the tables in `d2ast/keywords.go`:
`SimpleReservedKeywords`, `StyleKeywords`, `ReservedKeywordHolders`,
`CompositeReservedKeywords`, `BoardKeywords`, plus the value enumerations `NearConstants`,
`LabelPositions`, and `TooltipPositions`. Quoting is what separates a keyword from an
identifier — `f.Name.IsUnquoted()` is threaded through every check, so `"shape"` in quotes
is still an ordinary object ID.

**`d2ir` enforces placement, not values.** A non-composite reserved keyword must be the
last part of a key (`d2ir/d2ir.go:947`), `classes` and board keywords must appear at board
root scope, and quoted and unquoted names are kept distinct when matching fields
(`d2ir/d2ir.go:811`, `d2ir/pattern.go`).

**`d2compiler/compile.go` does the assignment.** The walk is:

| Function                                                       | Line               | Role                                                                                                                                                                                                     |
| -------------------------------------------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `compileMap`                                                   | 274                | walks an IR map; compiles `shape` **first** (later checks depend on it), then every other field; applies `classes` by re-entering with the class map                                                     |
| `compileField`                                                 | 346                | the dispatch — a bare style keyword is an error, a simple reserved keyword goes to `compileReserved`, `style` goes to `compileStyle`, anything else is a real child object (`EnsureChild`) and recursion |
| `compileReserved`                                              | 537                | the per-keyword switch: parse, validate, assign                                                                                                                                                          |
| `compileLabel` / `compilePosition`                             | 441, 478           | label text and language; `label.near` / `icon.near` / `tooltip.near`                                                                                                                                     |
| `compileStyle` / `compileStyleField` / `compileStyleFieldInit` | 788, 794, 811      | style keyword membership, then field allocation                                                                                                                                                          |
| `compileEdge*` / `compileArrowheads`                           | 856, 888, 923, 948 | the same machinery into `Edge.Attributes` and `Src`/`DstArrowhead`                                                                                                                                       |
| `compileClass` / `compileSQLTable`                             | 1000, 1060         | children become `d2target.Class` / `SQLTable` rows                                                                                                                                                       |
| `setDefaultShapes`                                             | 1656               | fills an empty `Shape.Value` (`rectangle`, or `text`/`code` for block strings)                                                                                                                           |

`compileReserved` is where "validate and move into a field" literally happens, one keyword
at a time:

```go
case "grid-rows":
    v, err := strconv.Atoi(scalar.ScalarString())
    if err != nil { c.errorf(scalar, "non-integer grid-rows %#v: %s", ...); return }
    if v <= 0   { c.errorf(scalar, "grid-rows must be a positive integer: %#v", ...); return }
    attrs.GridRows = &d2graph.Scalar{}
    attrs.GridRows.Value = scalar.ScalarString()
    attrs.GridRows.MapKey = f.LastPrimaryKey()
```

Note the pattern: the field is a `*Scalar`, so **presence means the user set it**, and
`MapKey` keeps the backlink to the AST node used for error reporting and by `d2oracle`.

Style values are the one exception to "validation lives in `d2compiler`":
`compileStyleFieldInit` only allocates the right `Style` field, and the actual checking —
numeric ranges, color validity, enum membership — is `Style.Apply`
(`d2graph/d2graph.go:315`).

**Cross-field rules run in a second phase**, after the whole board is compiled, because a
rule like "`3d` only on rectangles" depends on a `shape` that may be set later in the
source. `compileBoard` (`d2compiler/compile.go:87`) runs them in order:

- `validateKeys` / `validateKey` (1089, 1098) — shape-dependent rules: `width == height`
  on circles and squares, `3d` only on square/rectangle/hexagon, `double-border` only on
  square/rectangle/circle/oval, `constraint` only inside `sql_table`, `image` requires an
  `icon` and may not have children
- `validateLabels` (1152), `validateNear` (1170), `validatePositionsCompatibility` (1243),
  `validateEdges` (1263)
- `validateBoardLinks` (1296), which runs one level up in `compileIR` once every board
  exists

Errors do not stop compilation: `c.errorf` (`d2compiler/compile.go:263`) accumulates into a
`d2parser.ParseError`, so a single pass reports every problem with its source range.

### Geometry

All geometry lives in `lib/geo`:

- `geo.Point{X, Y}` — `float64`, y-axis pointing **down**.
- `geo.Box{TopLeft *Point, Width, Height}` — embedded in `Object`.
- `geo.Segment`, `geo.Vector`, `geo.Route`, `geo.Spacing{Top, Bottom, Left, Right}`.

Shape outlines (for border tracing and for fitting content inside non-rectangular shapes)
live in `lib/shape`: `Object.ToShape()` (`d2graph/layout.go:359`) maps the D2 shape name
to a `shape.Shape` and gives access to `GetInnerBox`, `GetDimensionsToFit`,
`GetInsidePlacement`, `TraceToShapeBorder`.

Label placement is expressed with `lib/label.Position` constants
(`INSIDE_MIDDLE_CENTER`, `OUTSIDE_TOP_LEFT`, …) that know how to compute a top-left point
on a box (`label.Position.GetPointOnBox`) or along a route
(`label.Position.GetPointOnRoute`).

### Sizing: what happens before layout

`Graph.SetDimensions` (`d2graph/d2graph.go:1502`) runs once per board, before any layout:

1. Allocates a `geo.Box` for every object.
2. Resolves user-specified label/icon position keywords into `Object.LabelPosition` /
   `Object.IconPosition`.
3. Measures every label with a `textmeasure.Ruler` (or looks it up in pre-measured
   `MeasuredTexts` — that is how the browser/wasm build avoids font metrics), storing the
   result in `LabelDimensions`.
4. Computes a starting `Width`/`Height` for every object: `DEFAULT_SHAPE_SIZE` (100) for
   unlabeled shapes, otherwise a size that fits label + icon + padding via
   `Object.SizeToContent` (`d2graph/d2graph.go:1130`), honoring `width`/`height`
   attributes and shape aspect-ratio constraints (circles/squares are square, ovals and
   persons have AR limits, clouds record a `ContentAspectRatio`).

After `SetDimensions`, **leaf sizes are final** (except where a layout engine deliberately
grows a box, e.g. ELK padding for many ports). Container sizes are _not_ final: containers
are sized by whichever layout engine positions their children.

Two helpers describe the space an object needs beyond its box:

- `Object.GetMargin()` / `Object.Spacing()` — extra space for outside labels, outside
  icons, and 3D/multiple offsets (`d2graph/layout.go:289`, `d2graph/d2graph.go:1881`).
  Layout engines add these to the box they hand to the underlying algorithm and subtract
  them afterwards (see ELK's `adjustments` map).
- `Object.GetModifierElementAdjustments()` — the `3d`/`multiple` pixel offsets that make
  the drawn shape bigger than its logical box.

### Special diagram markers

Certain containers are not laid out by the core engine at all. They are recognized by
predicates on `Object`:

| Predicate                                         | Trigger                                                | Handled by             |
| ------------------------------------------------- | ------------------------------------------------------ | ---------------------- |
| `IsSequenceDiagram()` (`d2graph/seqdiagram.go:7`) | `shape: sequence_diagram`                              | `d2layouts/d2sequence` |
| `IsGridDiagram()` (`d2graph/grid_diagram.go:3`)   | `grid-rows` / `grid-columns` set                       | `d2layouts/d2grid`     |
| `IsConstantNear()` (`d2graph/d2graph.go:1192`)    | `near: top-left` etc. (a constant, not another object) | `d2layouts/d2near`     |

`d2layouts.NestedGraphInfo` (`d2layouts/d2layouts.go:359`) turns these predicates into a
`GraphInfo` value that drives the recursive layout orchestration described in
[LAYOUT.md](./LAYOUT.md).

Sequence diagrams additionally classify their descendants — actors, spans, groups
(`IsSequenceDiagramGroup`), and notes (`IsSequenceDiagramNote`) — from the shape of the
references and edges, not from explicit keywords.

### Serialization

`d2graph/serde.go` can round-trip a graph through JSON. Because Go pointers cannot
survive JSON, the encoding replaces them with `AbsID` strings:

- `SerializedObject`/`SerializedEdge` are `map[string]interface{}` produced by marshalling
  the struct and then adding `"AbsID"` and `"ChildrenArray"` (as ID strings).
- `Edge.Src`/`Edge.Dst` become `AbsID` strings.
- `DeserializeGraph` rebuilds the parent/child/endpoint pointers from those IDs — creating
  **new** `*Object` values.

That last point is the source of the most important invariant in the layout code: after
calling an external layout plugin, every `*Object` pointer you held is stale. See
[LAYOUT.md](./LAYOUT.md#object-identity-across-the-boundary).

`CompareSerializedGraph` is used by tests (`d2graph/serde_test.go`, `e2etests`) to assert
that a serialize/deserialize round-trip preserves the layout-relevant fields.

## Stage 4: layout

Layout mutates the graph in place: it fills `Object.TopLeft`, may adjust
`Object.Width`/`Height`, sets `Object.LabelPosition`/`IconPosition` where they were not
user-specified, and fills `Edge.Route`, `Edge.IsCurve`, and `Edge.LabelPosition`.

The orchestration (nested diagrams, grids, sequence diagrams, constant nears, cross-graph
edge routing) lives in `d2layouts.LayoutNested`, and the engine interface itself is
`d2graph.LayoutGraph`. Both are documented in [LAYOUT.md](./LAYOUT.md).

## Stage 5: the render model (`d2target`)

`d2exporter.Export` (`d2exporter/export.go:22`) converts a laid-out `*d2graph.Graph` into
a `*d2target.Diagram`:

```go
type Diagram struct {
    Name   string
    Config *Config
    IsFolderOnly bool
    Description  string
    FontFamily     *d2fonts.FontFamily
    MonoFontFamily *d2fonts.FontFamily

    Shapes      []Shape
    Connections []Connection

    Root   Shape
    Legend *Legend

    Layers    []*Diagram
    Scenarios []*Diagram
    Steps     []*Diagram
}
```

What the export step does:

- **Flattens.** `Shape` has an `ID` string and a `Level int`; there are no parent pointers.
  Nesting is recoverable from the dotted `ID` and `Level`, and drawing order comes from
  `ZIndex`.
- **Bakes geometry.** `Shape.Pos`, `Width`, `Height` are integers; `Connection.Route` is
  the final polyline; label positions are strings that renderers resolve to points with
  `label.Position` helpers (`Shape.GetLabelTopLeft`, `Connection.GetLabelTopLeft`).
- **Resolves appearance.** Theme colors and per-theme special rules (`ContainerDots`,
  `OuterContainerDoubleBorder`, `Mono`, `C4`, …) are applied here, so renderers do not
  need a theme to draw. `applyStyles`/`applyTheme` in `d2exporter/export.go`.
- **Resolves shape synonyms.** `Shape.SetType` collapses `circle`→`oval`,
  `square`→`rectangle` — the distinction only exists as a hint for autolayout.
- **Carries `Config`.** `d2lib.Compile` re-attaches theme/sketch IDs to `Diagram.Config`
  after export so that the hash used for scoping CSS is unique per appearance
  (`d2lib/d2.go:86`).

`Diagram.BoundingBox()` / `NestedBoundingBox()` (`d2target/d2target.go:251`) compute the
extents including labels, icons, shadows, and 3D offsets; renderers use them to emit the
SVG viewBox and to apply padding/centering.

`Class` and `SQLTable` (`d2target/class.go`, `d2target/sqltable.go`) are embedded in
`Shape` and describe the row-level contents of those two composite shapes; connections can
target a specific row via `SrcTableColumnIndex`/`DstTableColumnIndex` on the graph edge,
which export turns into route endpoints on the correct row.

## Boards: layers, scenarios, steps

A `.d2` file can declare a tree of boards. Each board is a **separate `d2graph.Graph`** and
gets its own independent layout pass:

```go
// d2lib/d2.go:97
func compile(ctx, g, compileOpts, renderOpts) (*d2target.Diagram, error) {
    g.ApplyTheme(...)
    g.SetDimensions(...)
    d2layouts.LayoutNested(ctx, g, d2layouts.NestedGraphInfo(g.Root), coreLayout, edgeRouter)
    d := d2exporter.Export(ctx, g, ...)
    for _, l := range g.Layers    { d.Layers    = append(d.Layers,    compile(ctx, l, …)) }
    for _, l := range g.Scenarios { d.Scenarios = append(d.Scenarios, compile(ctx, l, …)) }
    for _, l := range g.Steps     { d.Steps     = append(d.Steps,     compile(ctx, l, …)) }
    return d, nil
}
```

Consequences:

- Layout engines never see the board tree; they always receive one board at a time.
- Boards that only exist to organize the tree are marked `IsFolderOnly` and render nothing.
- `d2svg.RenderMultiboard` renders the whole tree, and `Diagram.HashID` supplies a
  `MasterID` so that CSS/IDs are unique but stable across boards.

## Renderers and other consumers

Everything downstream reads `d2target.Diagram` only:

| Consumer                | Package                                                              |
| ----------------------- | -------------------------------------------------------------------- |
| SVG                     | `d2renderers/d2svg` (`Render`, `RenderMultiboard`)                   |
| Hand-drawn styling      | `d2renderers/d2sketch` (used from within d2svg)                      |
| ASCII/Unicode           | `d2renderers/d2ascii`                                                |
| Multi-board animation   | `d2renderers/d2animate`                                              |
| PNG / PDF / PPTX / GIF  | `lib/png`, `lib/pdf`, `lib/pptx`, `lib/xgif` (all rasterize the SVG) |
| LaTeX and icon bundling | `d2renderers/d2latex`, `lib/imgbundler`                              |

External plugins get one more hook after rendering: `Plugin.PostProcess` receives the SVG
bytes and may rewrite them (`d2cli/main.go:962` and friends).

## Coordinate system and invariants

- **Units** are SVG user units ("pixels"), `float64` in the graph, rounded to `int` for
  shapes in `d2target`.
- **Y grows downward.**
- **The origin is arbitrary.** Layout does not normalize the board to start at `(0,0)`;
  renderers compute a bounding box and translate. Nested graphs, however, _are_
  normalized: `d2layouts.PositionNested` assumes a nested graph's contents are positioned
  relative to `(0,0)` before being offset by the container's `TopLeft`.
- **Edge routes are absolute**, in the same space as object `TopLeft`s — never relative to
  a container (ELK returns parent-relative coordinates and converts them on the way out,
  `d2layouts/d2elklayout/layout.go:484`).
- **Containers enclose their children.** A container's box is computed from its laid-out
  contents (`d2layouts.FitToGraph`, or the engine's own container fitting).
- **Every object must have a finite position** after layout;
  `d2layouts.validateObjectPositions` (`d2layouts/d2layouts.go:533`) rejects infinities
  rather than letting them reach the renderer.
- **Object and edge order is significant** and is restored after layout
  (`d2layouts.SaveOrder`).

## Who mutates what

| Stage                              | May create/destroy objects              | May change sizes     | May change positions  | May change routes   |
| ---------------------------------- | --------------------------------------- | -------------------- | --------------------- | ------------------- |
| `d2compiler`                       | yes                                     | no (no geometry yet) | no                    | no                  |
| `Graph.SetDimensions`              | no                                      | yes (initial sizes)  | no                    | no                  |
| core layout (`LayoutGraph`)        | yes (external plugins replace pointers) | yes                  | yes                   | yes                 |
| `d2grid` / `d2sequence` / `d2near` | yes (sequence creates lifelines)        | yes                  | yes                   | yes                 |
| `d2layouts` orchestration          | moves objects between graphs            | container fitting    | offsets nested graphs | cross-graph routing |
| `d2exporter`                       | no                                      | no                   | no                    | no                  |
| renderers                          | no                                      | no                   | no                    | no                  |

Anything that runs after export is presentation-only; if a change affects the geometry, it
belongs in layout, not in a renderer.
