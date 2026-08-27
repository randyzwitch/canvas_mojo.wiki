# canvas_mojo backlog

What's deliberately *not* built yet, and why — plus where this
package's own scope ends. Everything here was considered directly
against a concrete question, not left unexamined by default; each
entry says what would make it worth building. For what's already
built and the reasoning behind it, see [Changelog](Changelog).

## Deferred on purpose, not forgotten

- **`UnsafePointer`-backed buffer** instead of `List[UInt8]` — a
  performance path, not a correctness one. This item's own condition
  was "don't reach for it before profiling says the `List`
  bounds-checking is actually the bottleneck," and profiling has since
  said so: a checked byte write measures 1.73ns against 0.26ns
  unchecked, which at three bytes a pixel was roughly half the cost of
  a solid fill.
  
  What that produced was narrower than this item, though, so the item
  stands. Storage is still a `List`; only the paths that had already
  established their bounds read and write through `unsafe_ptr` --
  `Canvas.write_pixel`/`read_pixel`, and the hot per-byte loops in
  deflate, the PNG codec and `downsample` (see the Changelog).
  `set_pixel`/`get_pixel` remain the checked entry points. Changing
  what `Canvas` *owns* is a different and larger question, and nothing
  has needed it: the measured cost was the check, not the container.
- **Blend modes beyond src-over** (multiply, screen, overlay, the rest
  of the Porter-Duff/CSS set) — a real raster feature, but nothing
  built so far has asked for one. Add when a concrete caller needs it,
  not speculatively. (Gradient fills are no longer on this list --
  see `gradient.mojo` in the [Changelog](Changelog).)
- **Named color palettes** — deliberately removed once already (see
  `color.mojo`'s history); belongs in an opt-in module if it ever
  comes back, not the core `Color` type.
- **Non-rectangular clipping** (clip to an arbitrary path/polygon, not
  just `push_clip`'s axis-aligned rect). Considered directly against
  the "solid chart-rendering foundation" question, not just left
  unexamined:
  a plot area -- the thing a clip actually exists to protect, keeping
  a line/bar/area series from drawing past its own axes -- is
  overwhelmingly rectangular in real charts; the primitives that
  natively *aren't* rectangular (`fill_arc`/`fill_ring_sector` for
  wedges/donuts) already bound their own drawing via their own angle/
  radius membership test and never needed a canvas-level clip to do
  it. A path-shaped clip is also a materially bigger feature than it
  sounds -- correctly antialiasing content *at* a clip's own curved
  boundary needs the same kind of per-pixel coverage math
  `fill_path_aa` just added, but applied as a *mask over subsequent
  drawing* rather than a one-shot fill, a real, separable feature with
  no concrete caller yet, not a small extension of the rect clip
  stack.
- **Canvas-to-canvas compositing/blitting** (drawing one `Canvas` onto
  another at an offset, e.g. compositing a pre-rendered legend swatch
  or background layer into a main chart). Deliberately *not* wrapped
  in a dedicated function: `Canvas` is `Copyable` and already exposes
  `get_pixel`/`set_pixel` publicly, so this is a direct few-line loop
  any caller (this module or a downstream charting layer) can already
  write today,
  nested `for`/`set_pixel(dst_x+x, dst_y+y, src.get_pixel(x,y))` --
  the same "don't build a wrapper for something already trivially
  expressible" reasoning `Transform2D`'s own docstring gives for not
  offering data-range convenience constructors.
- **Point-in-shape hit-testing as public API** (e.g. "is pixel (x,y)
  inside this bar" for hover/tooltip interactivity). `_point_in_
  polygon`/`_point_in_subpaths` (`primitives.mojo`/`path.mojo`) exist
  now as a side effect of `fill_polygon_aa`/`fill_path_aa`'s own
  coverage math and are trivially promotable to public names later,
  but nothing here promotes them today: real hit-testing in a chart
  is overwhelmingly a data-space question ("which data point is
  nearest the cursor," answered against the chart's own scales) that
  a downstream charting layer already has everything it needs to
  answer without ever touching a rendered raster, not a canvas-level
  concern to
  design speculatively ahead of a concrete interactive use case.
- **Marker/symbol shape presets** (star, cross, diamond, triangle --
  common scatter-plot marker shapes beyond a plain circle). Considered
  and deliberately left out: every one of these is already directly
  expressible with existing primitives (`fill_polygon`/`fill_polygon_
  aa` for triangle/diamond/star, two thick `draw_line_aa` calls for a
  cross) with no new canvas-level math behind any of them, unlike
  every primitive actually built this session (each needed its own
  real geometry or coverage algorithm). A marker preset library is a
  convenience/vocabulary layer that belongs one layer up, in whatever
  charting library gets built on top of this -- it's the one that
  knows which marker set an actual chart type wants, not `canvas`
  guessing ahead of time.
- **Selectable line joins/caps for hard-edged strokes** (miter/bevel/
  round, the way SVG/Canvas stroke APIs expose them). Not built:
  `draw_polyline_aa`/`draw_polygon_aa`'s per-sample "minimum distance
  across all segments" coverage test already produces a round-join-
  like result implicitly, with no join parameter needed, and thick
  hard-edged strokes with sharp/beveled corners haven't come up as a
  concrete chart-rendering need (thick stroked lines in charts are more often
  reached via `fill_path`/`fill_path_aa` -- a filled ribbon shape --
  than via a literal wide stroked polyline with a chosen join style).
  Real, isolable feature if a concrete need shows up later, not
  forgotten.
- **Sub-pixel-positioned axis-aligned rects** (`fill_rect` taking
  `Float64` bounds with edge antialiasing, instead of today's `Int`-
  only, always-pixel-aligned bounds). Considered specifically for
  tightly-packed bar charts/histograms, where many adjacent bars each
  independently rounding their edges to the nearest pixel can
  accumulate a visible width wobble across a wide chart. Left out for
  now: every other primitive in this package (including `Transform2D`
  itself, which rounds data-to-pixel positions down to a `Point`) is
  consistently integer-pixel-positioned, and introducing float bounds
  for exactly one primitive would be a real, isolated exception to
  that convention rather than a small addition -- worth building if a
  concrete chart surfaces visible wobble, not speculatively ahead of
  one.

## Explicitly out of scope for `canvas`

Anything chart-shaped — axes, scales, legends, series types, figure
layout. That's a higher-level charting library's job, built on top of
`canvas` and depending on it, never the reverse (see the repo root
`README.md`).

**Rich display integration** — a Julia/IPython-style `display()`
protocol, so a `Canvas` renders inline in a notebook. Built once on a
`display-protocol` branch (2026-08-20) and deleted unmerged on
2026-08-24: the display *protocol* is language- or ecosystem-level
infrastructure, and belongs in Mojo proper or in a package dedicated to
it, not bolted onto one drawing library. `canvas_mojo`'s side of that
contract is already complete anyway -- `write_png` produces the bytes
any such protocol would hand to a frontend. If Mojo grows a display
protocol, wiring a `Canvas` into it should be small and belongs
wherever the protocol lives.

## Foundation review: is this enough to build a charting library on?

Asked explicitly, not left implicit, at the end of a session spent
working through every "somewhat open" problem until none were left
that weren't either built or deliberately, documentedly deferred above
(see this file's own git history / the conversation this came out of
for the full trace): **yes.** What tipped this from "probably" to a
documented "yes" this round: `canvas` can now fill *any* shape it can
describe -- convex or not, self-intersecting or not, straight-edged or
curved, hard-edged or antialiased, flat or gradient-filled (linear or
radial), correctly hole-punched or union-merged depending on winding
rule -- which is the actual precondition for a higher-level charting
layer to render bar/line/area/scatter/pie/donut charts, stacked and
overlapping regions, and gradient-shaded fills without ever needing to
drop back down into raw pixel manipulation itself. Text can be
measured, aligned, rotated, and multi-line-laid-out, and now its
rotated footprint can be *known before drawing* (`measure_text_block`)
-- exactly what axis-tick-label placement needs. Every deferred item
above was considered and rejected for a concrete reason (usually:
already directly expressible with what exists, or genuinely belongs
one layer up in a charting library itself, which knows its own chart
vocabulary), not because it ran out of turn budget -- if that kind of
downstream work surfaces a real need for one of them, that's the
signal to build it then, not a sign this review missed something.

That argument is made from capability alone -- `canvas` can draw
anything a chart needs, therefore it's enough. [Coverage](Coverage)
checks the same claim from outside instead, against what real
visualizations actually use (Beagle's 41,000-visualization corpus) and
against the mark vocabulary Vega-Lite independently settled on. Both
agree with the conclusion here, which is worth more than either
argument alone.

That review did miss one thing, which is the useful part of having done
it: an ellipse turned out to be the single primitive shape a
trait-targeting caller could not draw exactly, because
`fill_path_aa` -- the escape hatch every other absent shape relies
on -- can only approximate one. Both `fill_ellipse_aa` and
`draw_ellipse_aa` were added to the trait as a result, making the
ellipse the only shape there carrying a fill *and* an outline.
