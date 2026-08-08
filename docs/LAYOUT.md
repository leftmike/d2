# Layout engine interface

This document describes the interface between D2's diagram representation and its layout
engines: the function types an engine must satisfy, how an engine is selected and invoked,
what an engine is given and what it must produce, the plugin protocol for out-of-process
engines, and the orchestration layer that composes engines for nested and special diagram
types.

It assumes familiarity with the data model described in [DIAGRAM.md](./DIAGRAM.md).

<!-- toc -->

- [Overview](#overview)
- [The core interface](#the-core-interface)
- [Selecting an engine](#selecting-an-engine)
- [The contract](#the-contract)
  - [What an engine is given](#what-an-engine-is-given)
  - [What an engine must produce](#what-an-engine-must-produce)
  - [What an engine may not assume](#what-an-engine-may-not-assume)
- [Orchestration: `d2layouts.LayoutNested`](#orchestration-d2layoutslayoutnested)
  - [Extraction and injection](#extraction-and-injection)
  - [Cross-graph edges and edge routing](#cross-graph-edges-and-edge-routing)
  - [Grid cell containers](#grid-cell-containers)
  - [Constant nears](#constant-nears)
  - [Object identity across the boundary](#object-identity-across-the-boundary)
- [Bundled core engines](#bundled-core-engines)
  - [dagre](#dagre)
  - [ELK](#elk)
- [Special-purpose layouts](#special-purpose-layouts)
  - [Grid](#grid)
  - [Sequence](#sequence)
  - [Near](#near)
- [The plugin layer (`d2plugin`)](#the-plugin-layer-d2plugin)
  - [`Plugin` and `RoutingPlugin`](#plugin-and-routingplugin)
  - [Feature flags](#feature-flags)
  - [Binary plugin protocol](#binary-plugin-protocol)
- [Adding a layout engine](#adding-a-layout-engine)
- [Testing](#testing)
- [Known rough edges](#known-rough-edges)

## Overview

There are two distinct notions of "layout engine" in the codebase, and keeping them apart
makes the rest of the design legible:

1. **Core layout** — a single function that positions the objects and routes the edges of
   one flat-ish graph. dagre and ELK are core layouts. This is the pluggable slot; it is
   what `--layout` selects.
2. **Special-purpose layouts** — grid, sequence diagram, and constant-`near` placement.
   These are _not_ pluggable. They are chosen by the shape of the D2 source, they are
   always the bundled implementations, and they are composed with the core layout by
   `d2layouts.LayoutNested`.

```
d2lib.compile
   └── d2layouts.LayoutNested(ctx, g, graphInfo, coreLayout, edgeRouter)
         │
         ├─ recurse into nested special diagrams (extract → layout → inject)
         │
         ├─ dispatch on GraphInfo.DiagramType:
         │     GridDiagram      → d2grid.Layout(ctx, g)
         │     SequenceDiagram  → d2sequence.Layout(ctx, g, coreLayout)
         │     default          → coreLayout(ctx, g)        ← dagre / ELK / plugin
         │
         ├─ d2near.Layout(ctx, g, constantNears)   (if any)
         │
         └─ edgeRouter(ctx, g, crossGraphEdges)    (if any)
```

The core layout is passed down the recursion unchanged, so a nested container that is not
a grid or sequence diagram is laid out by the same engine as the top level.

## The core interface

Two function types, both declared in `d2graph` (`d2graph/d2graph.go:154`):

```go
type LayoutGraph func(context.Context, *Graph) error
type RouteEdges  func(context.Context, *Graph, []*Edge) error
```

That is the entire interface. An engine is a function that mutates a `*d2graph.Graph` in
place. There is no separate result type, no options struct in the signature, and no
capability negotiation at call time — options are bound in when the function is resolved
(closures), and capabilities are checked separately (see [Feature flags](#feature-flags)).

`RouteEdges` is the optional second half: routing a set of edges in an already-positioned
graph, without moving anything. It is used for edges that cross a nested-diagram boundary,
where no single core layout run ever saw both endpoints.

The bundled engines expose adapters with exactly this shape:

```go
// d2layouts/d2dagrelayout/layout.go:66
func DefaultLayout(ctx context.Context, g *d2graph.Graph) error { return Layout(ctx, g, nil) }
func Layout(ctx context.Context, g *d2graph.Graph, opts *ConfigurableOpts) error

// d2layouts/d2elklayout/layout.go:150
func DefaultLayout(ctx context.Context, g *d2graph.Graph) error { return Layout(ctx, g, nil) }
func Layout(ctx context.Context, g *d2graph.Graph, opts *ConfigurableOpts) error
```

## Selecting an engine

`d2lib.CompileOptions` (`d2lib/d2.go:25`) carries the selection:

```go
type CompileOptions struct {
    ...
    Layout         *string                                        // engine name, e.g. "dagre"
    LayoutResolver func(engine string) (d2graph.LayoutGraph, error)
    RouterResolver func(engine string) (d2graph.RouteEdges, error)
}
```

Resolution happens in `getLayout`/`getEdgeRouter` (`d2lib/d2.go:154`):

- `applyConfigs` first fills `Layout` from the `d2-config.layout-engine` var in the source
  if the caller did not set it, then `applyDefaults` falls back to `"dagre"`. **`Layout`
  is therefore always non-nil by the time `getLayout` runs**, which means a library caller
  that supplies no `LayoutResolver` will fail — supply one. (The `D2_LAYOUT=dagre`
  environment branch in `getLayout` only applies when `Layout` is nil, i.e. when `compile`
  is driven directly rather than through `d2lib.Compile`.)
- `getEdgeRouter` asks `RouterResolver` for a router for the same engine name. A resolver
  may return `(nil, nil)` to mean "this engine does not route edges", in which case
  `d2layouts.DefaultRouter` is used.

Three callers wire this up differently:

| Caller                                         | Resolution                                                                                                                                                                |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CLI (`d2cli/main.go:425`)                      | `d2plugin.FindPlugin` over bundled + `$PATH` binary plugins, then `HydratePluginOpts` to bind CLI flags, returning `plugin.Layout`. Results are memoized per engine name. |
| Browser/wasm (`d2js/d2wasm/functions.go:198`)  | a fixed switch over `"dagre"` and `"elk"` returning the bundled `DefaultLayout` functions. No plugin discovery.                                                           |
| Library (`docs/examples/lib/1-d2lib/d2lib.go`) | user-provided closure; typically `d2dagrelayout.DefaultLayout`.                                                                                                           |

`RouterResolver` (`d2cli/main.go:450`) additionally checks the plugin's advertised
`ROUTES_EDGES` feature and that it implements `d2plugin.RoutingPlugin` before returning
`routingPlugin.RouteEdges`.

## The contract

### What an engine is given

`coreLayout(ctx, g)` is called with a graph in which:

- `g.Objects` is the flat list of objects to place, and `g.Edges` the edges to route. Both
  are in AST order.
- Every object has a non-nil `*geo.Box` with a **preferred `Width`/`Height` already set**
  by `Graph.SetDimensions` — for leaves this is the size needed to fit label and icon, and
  for containers that hold a nested special diagram it is the size the nested layout
  produced (`d2layouts.FitToGraph`). `TopLeft` is nil.
- Objects that came from a nested diagram have been **removed**: a sequence-diagram
  container, a grid container, or (in the grid case) a grid cell container appears as a
  single childless box of the right size. The engine never has to understand those diagram
  types.
- `g.Root` is a synthetic container carrying `Direction` (`down`/`right`/`left`/`up`),
  label, and icon for the board; `g.Root.Box` has been reset to an empty box.
- `Object.LabelPosition`/`IconPosition` are set only where the user specified them.
- `g.RootLevel` says how deep this graph was nested in the original board.

### What an engine must produce

On return, for the graph it was given:

1. Every object in `g.Objects` has a finite `TopLeft`, and a `Width`/`Height` (it may
   change them — dagre and ELK both grow containers to fit children).
2. Containers enclose their descendants.
3. Every edge in `g.Edges` has a `Route` of at least two points, in absolute coordinates,
   with endpoints on the source and target shape borders. `Edge.TraceToShape`
   (`d2graph/layout.go:414`) is the shared helper for the border trimming; both bundled
   engines call it. Set `Edge.IsCurve` if the route is a cubic path rather than a
   polyline.
4. `Object.LabelPosition`/`IconPosition` are filled in for every object that has a label or
   icon and no user-specified position. Both bundled engines do this through their own
   `positionLabelsIcons` helper (`d2layouts/d2dagrelayout/layout.go:546`,
   `d2layouts/d2elklayout/layout.go:1110`) before running the algorithm, because the
   chosen position changes how much space the box needs.
5. `Edge.LabelPosition` is set for every edge with a label (typically
   `label.InsideMiddleCenter`).

Nested graphs additionally get normalized by the orchestrator, which assumes the contents
of a laid-out nested graph are positioned relative to `(0,0)`.

### What an engine may not assume

- **It may not assume the graph is the whole diagram.** The same function is called once
  per board and once per nested container.
- **It may not assume `g.Objects` pointers are the ones the caller holds** — it is
  explicitly allowed to replace them (an out-of-process plugin necessarily does, since the
  graph is rebuilt from JSON). The orchestrator re-resolves everything by `AbsID` after
  each call.
- **It may not rely on features it did not declare.** `top`/`left` locked positions,
  container dimensions, `near: <object>`, and container-to-descendant edges are all opt-in
  via feature flags; when a flag is missing, the CLI rejects the diagram with an
  explanatory error rather than silently producing something wrong.
- **It should preserve declaration order semantics.** ELK is configured with
  `considerModelOrder`, and the orchestrator restores object/edge slice order after layout
  (`d2layouts.SaveOrder`), but an engine that reorders `ChildrenArray` will change results.

## Orchestration: `d2layouts.LayoutNested`

`d2layouts.LayoutNested` (`d2layouts/d2layouts.go:78`) is the recursive driver. Its
signature is the whole story:

```go
func LayoutNested(ctx context.Context, g *d2graph.Graph, graphInfo GraphInfo,
                  coreLayout d2graph.LayoutGraph, edgeRouter d2graph.RouteEdges) error
```

`GraphInfo` says what kind of diagram _this_ graph is:

```go
type GraphInfo struct {
    IsConstantNear bool
    DiagramType    DiagramType   // "" | "grid-diagram" | "sequence-diagram"
}
```

and is computed from an object with `NestedGraphInfo` (`d2layouts/d2layouts.go:359`).

The algorithm, top-down from `g.Root`:

1. **Walk children.** For each object, compute its `GraphInfo`.
2. **Recurse into anything special.** If a child is a grid diagram, a sequence diagram, or
   a constant near, extract it into its own `*d2graph.Graph` and call `LayoutNested` on
   that graph, then size the placeholder container to the result with `FitToGraph`.
3. **Lay out this graph.** Dispatch on `graphInfo.DiagramType` to `d2grid.Layout`,
   `d2sequence.Layout`, or `coreLayout`.
4. **Place constant nears** with `d2near.Layout`, which needs the rest of the diagram to
   be positioned first.
5. **Re-inject** every extracted nested graph into its container and offset it by the
   container's final `TopLeft` (`InjectNested` + `PositionNested`).
6. **Restore and route cross-graph edges** with `edgeRouter`.
7. **Validate** that no object ended up at an infinite coordinate.

### Extraction and injection

`ExtractSubgraph(container, includeSelf)` (`d2layouts/d2layouts.go:375`) is the surgical
core. It:

- creates a new `Graph` whose `Root` borrows the container's attributes, label position,
  and icon position, and whose `RootLevel` preserves nesting depth;
- moves the descendant objects and the edges whose _both_ endpoints are descendants into
  the new graph;
- returns the edges with exactly one endpoint inside as `externalEdges`, paired with
  `edgeIDs{srcID, dstID}` — the `AbsID`s captured _before_ any layout runs, because the
  pointers will go stale;
- rewires `Parent`/`Children`/`ChildrenArray` on both sides.

`InjectNested` reverses the move, and `PositionNested` translates the nested contents
(objects and edge routes) by the container's `TopLeft`, relying on the nested layout having
produced coordinates relative to `(0,0)`.

Because extraction and injection append to `g.Objects`/`g.Edges`, the original slice order
is destroyed; `SaveOrder` captures it up front and a deferred `restoreOrder` puts it back
(`d2layouts/d2layouts.go:52`).

### Cross-graph edges and edge routing

An edge from a shape inside a sequence diagram to a shape outside it can never be routed
by a single core layout run — neither the inner nor the outer graph contains both
endpoints. Those edges are held aside during layout and routed at the end:

```go
edgeRouter(ctx, g, extractedEdges)
```

The default implementation is deliberately minimal (`d2layouts.DefaultRouter`,
`d2layouts/d2layouts.go:347`): a straight line between the two centers, trimmed to the
shape borders with `TraceToShape`, with the label placed at the middle. An engine that can
do better advertises `ROUTES_EDGES` and implements `RouteEdges`; the CLI's
`RouterResolver` then supplies it instead.

Because a routing plugin may also be out-of-process (and therefore replaces objects), the
orchestrator re-resolves `e.Src`/`e.Dst` by `AbsID` both before and after the routing call
(`d2layouts/d2layouts.go:304` and `:324`).

### Grid cell containers

Grid cells that are themselves containers get a two-pass treatment
(`d2layouts/d2layouts.go:99`), documented in the source with ASCII diagrams:

1. Extract the cell **including itself** (`includeSelf=true`), run `LayoutNested` on it
   with a default `GraphInfo` so the core layout arranges its contents, re-inject it, and
   normalize its contents relative to the cell's own `TopLeft`.
2. Extract it again **excluding itself**, so the grid layout sees a plain box.

The split matters for edge routing: edges that terminate on the cell itself stay in the
grid graph and are routed by grid layout, while edges that reach _into_ the cell become
cross-graph edges routed by `edgeRouter`.

### Constant nears

An object with `near: top-left` (a constant, not another object) is not part of the main
layout at all. It is extracted with `includeSelf=true`, laid out on its own as an ordinary
graph, and collected into `constantNears`. After the main layout completes, `d2near.Layout`
positions each one relative to the bounding box of everything else, in three passes
(vertical centers, then horizontal centers, then corners) so that corner-anchored objects
can account for the space already taken by center-anchored ones.

Note that `near: <some object>` is a different feature — it is handled by layout engines
that declare `NEAR_OBJECT` (TALA does; dagre and ELK do not).

### Object identity across the boundary

The single most important invariant when working on this code:

> After calling `coreLayout` or `edgeRouter`, every `*d2graph.Object` and `*d2graph.Edge`
> pointer you were holding may be dangling. Re-resolve by `AbsID`.

The reason is `d2plugin.execPlugin.Layout` (`d2plugin/exec.go:150`): it serializes the
graph, runs a subprocess, and calls `d2graph.DeserializeGraph(stdout, g)`, which
constructs brand-new `Object` values. `LayoutNested` therefore rebuilds an
`AbsID → *Object` map after each layout call and looks up every reference it kept
(`d2layouts/d2layouts.go:130`, `:279`), returning
`could not find object %#v after layout` if an engine dropped or renamed something.

This is also why extraction records `edgeIDs` rather than trusting `edge.Src`/`edge.Dst`.

## Bundled core engines

Both bundled engines are JavaScript libraries executed through `lib/jsrunner`, which
abstracts over the Goja interpreter (native builds) and the host JS engine (wasm builds):

```go
// lib/jsrunner/jsrunner.go
type JSRunner interface {
    RunString(code string) (JSValue, error)
    NewObject() JSObject
    Set(name string, value interface{}) error
    WaitPromise(ctx context.Context, val JSValue) (interface{}, error)
    Engine() Engine        // Goja | Native
    MustGet(string) (JSValue, error)
}
```

The JS bundles are embedded in the binary (`dagre.js`, `elk.js`, plus a `setup.js` shim per
engine; see `layout_embed.go` / `elk_embed.go` and their `_wasm` variants, which pick
compressed vs. plain sources per build).

### dagre

`d2layouts/d2dagrelayout/layout.go`

- **Model mapping.** Objects are registered with an `objectMapper`
  (`d2layouts/d2dagrelayout/object_mapper.go`) that assigns each one a numeric string ID —
  D2 IDs can contain characters that break the generated JS, so identity is indirected
  rather than escaped. Containers are expressed with `g.setParent`.
- **Graph attributes.** `rankdir` comes from `Root.Direction`; `ranksep` is derived from
  the largest edge label so labels fit between ranks; `nodesep`/`edgesep` are the
  user-configurable options (`ConfigurableOpts`).
- **Container edges.** dagre cannot connect to a container, so `getEdgeEndpoints`
  (`d2layouts/d2dagrelayout/layout.go:378`) redirects an edge that ends on a container to
  the head/tail of the container's longest edge chain, and the resulting route is later
  chopped where it crosses the container's border.
- **Reading results back.** Node centers are converted to `TopLeft`; edge points are copied
  (reversed for `<-` edges, whose logical direction is the opposite of the drawn one).
- **Post-processing.** `adjustRankSpacing`, `adjustCrossRankSpacing`, and
  `fitContainerPadding` correct spacing dagre does not model (outside labels, container
  padding); short first/last segments are extended so arrowheads are not degenerate; then
  `TraceToShape` trims to the border and the polyline is converted into a curve
  (`IsCurve = true`).
- **Declared features:** none. dagre supports neither `top`/`left`, container dimensions,
  `near: <object>`, nor container-to-descendant edges.

### ELK

`d2layouts/d2elklayout/layout.go`

- **Model mapping.** ELK takes a JSON graph, so D2 builds a mirror tree of `ELKNode`,
  `ELKEdge`, `ELKPort`, `ELKLabel` structs with `AbsID`s as IDs and hands ELK the marshalled
  graph, then unmarshals the mutated graph back.
- **Coordinates are parent-relative.** ELK returns child coordinates relative to their
  container, and edge sections relative to the edge's `container`. The read-back walk adds
  the parent offset to produce D2's absolute coordinates
  (`d2layouts/d2elklayout/layout.go:484`).
- **Margins.** Outside labels/icons are modeled by inflating each node by
  `Object.SpacingOpt(...)` before layout and deflating it afterwards, shifting descendants
  and the affected edge endpoints to match (the `adjustments` map).
- **Ports.** `sql_table` row-level connections become ELK ports (`srcPortID`/`dstPortID`),
  and nodes with several incoming or outgoing edges are widened by `port_spacing` so the
  endpoints do not collide.
- **Options.** `ConfigurableOpts` exposes `elk.algorithm`, `spacing.nodeNodeBetweenLayers`,
  `elk.padding`, `spacing.edgeNodeBetweenLayers`, and `elk.spacing.nodeSelfLoop`; a larger
  fixed set (`elkOpts`) is always applied, including `HierarchyHandling:
INCLUDE_CHILDREN` and the model-order settings that keep output stable with respect to
  declaration order.
- **Post-processing.** `TraceToShape` for borders, then `deleteBends` removes the spurious
  bends ELK sometimes emits.
- **Declared features:** `CONTAINER_DIMENSIONS`, `DESCENDANT_EDGES`.
- **wasm.** `d2layouts/d2elklayout/wasm.go` duplicates the graph-construction half as
  `ConvertGraph` so the JS host can call ELK natively and hand the result back.

## Special-purpose layouts

These are invoked by `LayoutNested`, not by `--layout`, and each one owns a whole graph.

### Grid

`d2grid.Layout(ctx context.Context, g *d2graph.Graph) error` (`d2layouts/d2grid/layout.go:25`)

Lays out `g.Root`'s children in rows/columns. `gridDiagram`
(`d2layouts/d2grid/grid_diagram.go`) interprets the keywords: `grid-rows`/`grid-columns`
(and which was written first, which decides row- vs. column-directed fill),
`grid-gap`/`vertical-gap`/`horizontal-gap`. With both rows and columns given it uses
`layoutEvenly` (uniform row heights and column widths); otherwise `layoutDynamic` searches
for a balanced arrangement, bounded by the thresholds in `d2layouts/d2grid/constants.go`.

It sizes `g.Root` to the content plus padding via `SizeToContent`, places the content
inside the shape's inner box, and does its own straight-line routing for edges between
cells. Grid children may not have edges to descendants — nested content is handled by the
grid-cell extraction described above.

Notably, grid layout does **not** receive `coreLayout`: everything inside a grid cell has
already been laid out before grid layout runs.

### Sequence

`d2sequence.Layout(ctx context.Context, g *d2graph.Graph, layout d2graph.LayoutGraph) error`
(`d2layouts/d2sequence/layout.go:19`)

Builds a `sequenceDiagram` (`d2layouts/d2sequence/sequence_diagram.go`) from the root's
children (actors) and the edges between their descendants (messages), then positions
actors along the top, spans and notes down each lifeline, and groups around them. It
appends the generated lifeline edges to `g.Edges` and rewrites `Root.ChildrenArray` to the
actors and top-level groups it produced.

The `layout` parameter is part of the signature so that a sequence diagram could delegate
to the core engine, but the current implementation does not use it.

`d2sequence.IsLifelineEnd` is consulted during extraction, because a lifeline's `Dst` is a
synthetic object that does not exist in the object graph (`d2layouts/d2layouts.go:400`).

### Near

`d2near.Layout(ctx context.Context, g *d2graph.Graph, constantNearGraphs []*d2graph.Graph) error`
(`d2layouts/d2near/layout.go:35`)

Runs last. Each constant-near graph has already been laid out on its own; this places it
relative to the bounding box of the rest of the diagram and merges its objects and edges
back into `g`. Its private `boundingBox` deliberately differs from
`d2target.BoundingBox`: it considers shapes and outside labels but excludes other
near-anchored content, which gives a more natural sense of "center".

## The plugin layer (`d2plugin`)

`d2plugin` is how the CLI turns an engine _name_ into a `LayoutGraph`, and how engines that
do not live in this repository (notably TALA) participate.

### `Plugin` and `RoutingPlugin`

`d2plugin/plugin.go:68`

```go
type Plugin interface {
    Info(context.Context) (*PluginInfo, error)
    Flags(context.Context) ([]PluginSpecificFlag, error)
    HydrateOpts([]byte) error
    Layout(context.Context, *d2graph.Graph) error
    PostProcess(context.Context, []byte) ([]byte, error)
}

type RoutingPlugin interface {
    RouteEdges(context.Context, *d2graph.Graph, []*d2graph.Edge) error
}
```

- `Info` returns a `PluginInfo` with the engine's name, help text, `Type`
  (`bundled`/`binary`), and its `Features`.
- `Flags` declares CLI flags (`--dagre-nodesep`, `--elk-algorithm`, …); `HydratePluginOpts`
  reads their values back out of the CLI state and hands them to `HydrateOpts` as JSON,
  which each plugin unmarshals into its own `ConfigurableOpts`.
- `Layout` is the adapter to `d2graph.LayoutGraph` — the resolver returns the method value
  `plugin.Layout` directly.
- `PostProcess` gets a chance to rewrite the rendered SVG bytes (`d2cli/main.go:962`).

Bundled plugins register themselves in `init()` and can be compiled out with build tags:
`plugin_dagre.go` (`//go:build !nodagre`), `plugin_elk.go` (`//go:build !noelk`).

Discovery is `ListPlugins` (`d2plugin/plugin.go:114`): the bundled slice, plus every
executable named `d2plugin-*` found on `$PATH`, with bundled winning on name collisions.
`FindPlugin` does a case-insensitive name match.

### Feature flags

`d2plugin/plugin_features.go`. A plugin advertises what it supports; `FeatureSupportCheck`
validates the compiled graph against that list _before_ rendering and produces a
user-facing error naming the offending object and engine.

| Feature                | Meaning                                                           | dagre | ELK |
| ---------------------- | ----------------------------------------------------------------- | ----- | --- |
| `near_object`          | `near` may reference another object, not just a constant          | ✗     | ✗   |
| `container_dimensions` | `width`/`height` may be set on containers                         | ✗     | ✓   |
| `top_left`             | `top`/`left` keywords (locked positions)                          | ✗     | ✗   |
| `descendant_edges`     | containers may connect to their own descendants, incl. self-loops | ✗     | ✓   |
| `routes_edges`         | plugin also implements `RoutingPlugin`                            | ✗     | ✗   |

A `nil` `Features` slice means "old plugin, skip checking". `FeatureSupportCheck` is called
by the CLI (`d2cli/main.go:592`) and by the e2e tests; it is _not_ called by
`d2lib.Compile`, so library and wasm callers that want the same diagnostics must call it
themselves.

`d2layouts/d2layoutfeatures` holds the same three string constants without the `d2plugin`
dependency, for consumers that cannot import the plugin package.

### Binary plugin protocol

`d2plugin/exec.go` implements `Plugin` on top of a subprocess; `d2plugin/serve.go`
implements the other side, so an out-of-tree engine can be written in Go with
`xmain.Main(d2plugin.Serve(myPlugin))`. `cmd/d2plugin-dagre/main.go` is a working example.

| Subcommand    | stdin                                                                                 | stdout                                                |
| ------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| `info`        | —                                                                                     | JSON `PluginInfo`                                     |
| `flags`       | —                                                                                     | JSON `[]PluginSpecificFlag`                           |
| `layout`      | JSON `SerializedGraph`                                                                | JSON `SerializedGraph` (positions + routes filled in) |
| `routeedges`  | JSON `{g, gEdges}` — the whole graph, and a graph whose `Edges` are the ones to route | JSON `SerializedGraph`                                |
| `postprocess` | SVG bytes                                                                             | SVG bytes                                             |

Errors are reported by exiting non-zero and writing to stderr; `execPlugin` surfaces the
stderr text in the returned error. Flag values are passed as `--<tag> <value>` arguments.
`layout` and `routeedges` are given a two-minute timeout, `info`/`flags` ten seconds.

The wire format is `d2graph.SerializeGraph`/`DeserializeGraph`
([DIAGRAM.md § Serialization](./DIAGRAM.md#serialization)): pointers are replaced by
`AbsID` strings. Two consequences for plugin authors:

- Only the JSON-tagged fields cross the boundary. `AST`, `Map`, `References`, `Theme`, and
  the board tree do not. Configuration that must reach a plugin travels in `Graph.Data`,
  which is populated from `vars.d2-config`.
- The returned graph must contain the same objects, identified by the same `AbsID`s. The
  orchestrator will error out if an ID it expects has disappeared.

## Adding a layout engine

For an engine bundled in this repository:

1. Create `d2layouts/<name>/layout.go` exposing
   `Layout(ctx, *d2graph.Graph, *ConfigurableOpts) error` and a
   `DefaultLayout(ctx, *d2graph.Graph) error` adapter.
2. Satisfy [the contract](#the-contract): positions, sizes, routes traced to borders,
   label and icon positions, edge label positions.
3. Add `d2plugin/plugin_<name>.go` with a `Plugin` implementation — `Info` (name, help,
   accurate `Features`), `Flags`, `HydrateOpts`, `Layout`, `PostProcess` — and register it
   in `init()`. Gate it behind a `no<name>` build tag if it should be strippable.
4. If it can route arbitrary edge sets, implement `RoutingPlugin` and declare
   `ROUTES_EDGES`.
5. Wire it into the wasm switch (`d2js/d2wasm/functions.go:198`) if it should work in the
   browser.
6. Add e2e coverage (see below).

For an engine outside this repository: implement the [binary
protocol](#binary-plugin-protocol) — most simply with `d2plugin.Serve` — and install the
binary as `d2plugin-<name>` on `$PATH`. `d2 --layout=<name>` will then find it.

## Testing

- `e2etests/` renders a large corpus through a chosen engine and compares against golden
  SVGs; `e2e_test.go:128` shows the harness wiring a `LayoutResolver`, and `:153` shows it
  running `FeatureSupportCheck`. It also round-trips each graph through `serde` to catch
  serialization regressions.
- `d2layouts/d2grid/layout_test.go` and `d2layouts/d2sequence/layout_test.go` unit-test the
  special layouts.
- `d2chaos/` generates random diagrams and checks that layout does not crash or produce
  invalid geometry.

## Known rough edges

Worth knowing before changing this code:

- `d2sequence.Layout` accepts a `d2graph.LayoutGraph` it never uses.
- `d2layouts.DiagramType` declares `ConstantNearGraph`, but constant nears are actually
  signalled by the separate `GraphInfo.IsConstantNear` boolean; the constant is unused.
- `d2layouts.DefaultRouter` is explicitly a placeholder (straight center-to-center lines);
  grid layout's cell-to-cell routing is a separate but currently identical placeholder.
- `d2lib.getLayout` will dereference a nil `LayoutResolver` if a caller sets `Layout`
  without a resolver — in practice every path through `d2lib.Compile` sets `Layout` via
  `applyDefaults`, so a resolver is effectively mandatory.
- Feature checking lives in the CLI, not in `d2lib`, so library callers can silently feed
  an engine a diagram it cannot express.
