# canvas_mojo backlog

What's deliberately *not* built yet, and why — plus where this
package's own scope ends. Everything here was considered directly
against a concrete question, not left unexamined by default; each
entry says what would make it worth building. For what's already
built and the reasoning behind it, see [Changelog](Changelog).

## Deferred on purpose, not forgotten

Two entries have left this list by being built rather than by being
reconsidered: **non-rectangular clipping**, now
`Canvas.push_clip_path` (an antialiased coverage mask, nested and
intersected, with `pop_clip_path` to match), and **canvas-to-canvas
compositing**, now `canvas.compose.draw_canvas` (offset, clip-aware,
with an optional layer opacity). Both are in the source rather than
the Changelog, which has not caught up with them yet.

- **A fused supersample-and-downsample API** (`begin_supersampled` /
  `end_supersampled`, #391, from #364 item 3) -- record a region's
  drawing, replay it per output band at the supersample factor, and
  downsample each band, so the full intermediate never materializes.
  Deferred with the blocking question answered rather than open.

  The consumer could not tell from outside whether text could be
  replayed per band, and said that if it could not, the API would be a
  no-op for charts, since every chart has axis labels. **It can, and
  half of it already is.** A glyph reaches the canvas by one of two
  routes: a cached coverage mask composited row by row
  (`_composite_glyph_mask`), where restricting to a band is a clamp on
  a loop that already intersects each row with the canvas and the
  clip; or, when the glyph is not cached, a direct `fill_path_aa` of
  its outline, which is exactly what the batch records as `_OP_PATH`
  and replays per band today. What stops text from being recorded now
  is that `draw_text` flushes a pending batch up front, an ordering
  choice, not a limit of the rasterizer.

  The prize is real and larger than the consumer measured. On v0.32.0,
  a chart-shaped scene at 800x600 supersampled by 3 -- 200 gridlines
  and 2,000 markers -- spends 1,881 us allocating and clearing the
  16.5 MB intermediate and 782 us downsampling it, against 3,630 us of
  actual drawing: **42% in the two phases fusion would remove**, where
  #391 reported 23.5% at v0.29.0. Measured on its own the intermediate
  is 474 us, so most of that 1,881 us is the churn of allocating one
  16.5 MB buffer per render while the last one is freed. Holding the
  scratch and re-clearing it does not help: `fill` over a kept canvas
  measured 572 us against 474 us for a fresh one, because the
  constructor allocates uninitialized and lets each band first-touch
  its own rows (the #380 rule).

  **A spike says the shape loses anyway, which is the real reason this
  is deferred.** Taking only the two phases fusion replaces, on
  identical pixel work: the current form -- one 16.5 MB intermediate
  allocated, cleared and downsampled whole -- measured 2,716 us, and a
  band-wise form -- a 2400x60 scratch cleared and downsampled per band,
  30 bands, no copy back -- measured **5,952 us, 2.2x slower**. The
  per-band overheads (a task group and an output allocation per
  `downsample` call, a clear per band) cost far more than the
  allocation churn they avoid, which is the same lesson as
  `_MIN_PARALLEL_PIXELS` and `_read_local_bands`: many small parallel
  calls lose to one large one. A real implementation would fuse inside
  a single parallel pass with a thread-local scratch rather than
  calling `downsample` per band, so the spike is not the last word --
  but it means the design has to recover about 3.2 ms of overhead to
  collect about 1.4 ms of allocation churn, and nothing measured so
  far suggests it can.

  What would make it worth building: a consumer that has measured the
  gain end to end and wants it, rather than the ceiling above. The
  cheap way to get that number without committing this package to a
  permanent API is a strip-wise render on the consumer's side, which
  the trait's rectangle clip (#403) now makes expressible: for each
  output strip, clip to its rows at the supersampled scale, draw, and
  downsample the strip. That pays the drawing cost once per strip, so
  it also measures the crossover #391 worried about -- the point where
  replaying geometry costs more than the buffer it avoids -- on the
  consumer's real scenes rather than on a guess. If that shows a win
  at a strip count a chart can live with, the recorded version is
  worth building and this entry should become an issue again.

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
- **Named color palettes** were removed from `Color` once (see
  `color.mojo`'s history) and came back on their own terms as
  `canvas.named_colors` (#222): the CSS names as comptime constants in
  an opt-in module, not on the core type. What stays deferred is a
  *palette* -- an ordered set for categorical series -- which is chart
  vocabulary and belongs one layer up.
- **Point-in-shape hit-testing** left this list with #213:
  `Path.in_fill` and `Path.in_stroke` are public, under either fill
  rule, alongside `Transform2D.inverse_point` for the data-space
  question ("which data point is nearest the cursor") that a chart
  usually asks first and `Path.bounds()` for a coarse pass.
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
  round on `draw_line`/`draw_polyline`/`draw_polygon`, the way SVG and
  Canvas stroke APIs expose them). The *antialiased* strokes have had
  real `LineCap` and `LineJoin` parameters since the stroke was
  rewritten to fill its own outline, so this is now only about the
  hard-edged family -- which is definitionally 1px Bresenham, where a
  join style has nothing to act on. A thick hard-edged stroke with a
  chosen join would mean giving those functions a width first, and
  thick strokes in charts are reached through the antialiased path or
  through `fill_path`/`fill_path_aa` as a filled ribbon instead. Real,
  isolable feature if a concrete need shows up.
- **Anti-aliased axis-aligned rects** (`fill_rect` with `Float64`
  bounds and edge coverage). Since #244 every `Int`-taking primitive
  on the trait has a `Float64` overload, and `fill_rect`'s snaps each
  edge to the nearest pixel boundary -- so a tightly-packed bar chart
  no longer accumulates a width wobble from each bar rounding on its
  own, which was the case that raised this. What remains deferred is
  a rect whose edges carry partial coverage: that is `Path.rect` with
  `fill_path_aa` today, and a dedicated primitive is worth building
  only if that route measures as a cost in a real chart.
- **Progressive JPEG** (`read_jpeg` raises on SOF2). Baseline covers
  what cameras and most encoders write by default; progressive needs
  a coefficient buffer for the whole image and the spectral-selection
  and successive-approximation passes on top of it, roughly the size
  of the baseline decoder again. Worth building when a caller has a
  progressive file in hand, not before.
- **CFF subsetting in `PdfCanvas`**. A CFF-flavored OpenType font is
  embedded whole (`FontFile3`), which is correct but adds the entire
  file per document -- a few hundred kilobytes for a Nimbus face --
  where a TrueType font adds a few kilobytes of subset. Subsetting a
  CFF program means rewriting its INDEX structures and charset, a
  separate job from the `glyf`/`loca` rebuild `pdf_font.mojo` does.
  Do it if PDF size with CFF fonts turns out to matter to someone.
- **Color emoji and text on a path in `PdfCanvas`**. A color bitmap
  glyph has no outline in the embedded program and draws nothing;
  text on a path has no `DrawTarget` form and stays raster and SVG
  only. Both are reachable through `text_outline`/`text_path` as
  shapes today, which is what a chart needs of them.
- **Linear-light blending in `SvgCanvas` and `PdfCanvas`**. The SVG
  backend asks for it with `color-interpolation="linearRGB"` and
  viewers mostly ignore the request; PDF has no such switch. Both keep
  the setting for `color_space` and otherwise leave it to the raster
  backend, which is the only place it can be guaranteed.
- **A tiled renderer** (each worker owning a screen tile with an
  L1-resident accumulator, instead of row bands), step 5 of #382.
  Deliberately not built, from a measurement taken after the batch
  landed (v0.29.0, 2026-09-10): pinning the whole process to the L3
  slice that holds the canvas is still worth 1.7x-2x on a large single
  shape (the r=250 disk 137 -> 82 us, the donut 73 -> 37) and
  1.1x-1.4x on the chart-shaped batch rows (2,000 mixed disks 1,280 ->
  917 at 32 pinned threads, 2,000 path markers 2,553 -> 1,813 on one
  slice), but that gain is task *placement*: every worker sitting on
  the slice the canvas lives in. A tile still writes the shared canvas,
  and the accumulator locality a tile would add is what the per-band
  scratch already provides. What would make it worth building: a
  runtime way to place tasks on a chosen CCX (upstream), or a canvas
  allocated across slices so no placement is wrong -- either of which
  is a change to where the pixels live, not to how they are split.
  The same run showed 32 pinned threads beating 64 unpinned on the
  compute-bound batch rows, which is a worker-cap question, filed
  separately.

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
