# canvas_mojo architecture

Where to start, and which of this package's several drawing paths
actually fits what you're building. For what's built and why, see
[Changelog](Changelog); for what's deliberately not, see
[Backlog](Backlog).

```mermaid
flowchart LR
    Start(["canvas_mojo"]) --> Pick{"Pixels or markup?"}

    Pick -->|"raster"| Canvas["Canvas(width, height, fill)"]
    Pick -->|"vector"| Svg["SvgCanvas(width, height)"]

    Canvas --> Draw
    Svg --> Draw

    subgraph Draw["Draw — same DrawTarget methods on either backend"]
        direction TB
        Prim["Shape primitives<br/>fill_circle_aa, fill_rect,<br/>fill_arc_aa, draw_line_aa …"]
        PathAPI["Path<br/>move_to → line_to / curve_to / arc_to<br/>→ fill_path_aa / stroke_path_aa"]
        Text["draw_text<br/>(fontconfig → native TTF parser<br/>→ fill_path_aa)"]
        Grad["LinearGradient / RadialGradient<br/>(fill source for either above)"]

        Text --> PathAPI
        Grad -.->|"optional fill"| Prim
        Grad -.->|"optional fill"| PathAPI
    end

    Canvas --> Png["write_png / write_bmp<br/>→ files on disk"]
    Svg --> Str["to_string()<br/>→ SVG markup"]
```

## Two backends, one interface

`Canvas` (`canvas_mojo/buffer.mojo`) rasterizes into an in-memory RGB
pixel buffer. `SvgCanvas` (`canvas_mojo/vector/svg.mojo`) accumulates
SVG markup instead — no anti-aliasing math of its own, since an SVG
viewer does that at whatever resolution it's displayed at. Both
implement `DrawTarget` (`canvas_mojo/vector/draw_target.mojo`): the
same `fill_rect`, `draw_line_aa`, `fill_circle_aa`, `fill_arc_aa`,
`fill_ring_sector_aa`, `stroke_path_aa`, `fill_path_aa`, and
`fill_rect_gradient` work against either. Pick `Canvas` when you need
actual pixels (a PNG to embed, a notebook preview); pick `SvgCanvas`
when the *viewer* should own resolution and zoom.

## Three ways to put ink on either one

**Shape primitives** (`canvas_mojo/primitives.mojo`) — call a function
per shape: `fill_rect`, `fill_circle_aa`, `draw_arc_aa`,
`fill_ring_sector_aa`, and their hard-edged/AA and stroke/fill
variants. The fastest path from "I know what shape I want" to a
drawn shape. See `examples/circles.mojo`, `examples/arc.mojo`,
`examples/fill_rule.mojo`.

**Path** (`canvas_mojo/path.mojo`) — build arbitrary geometry with
`move_to`/`line_to`/`quadratic_curve_to`/`cubic_curve_to`/`arc_to`/
`close`, then `fill_path_aa`/`stroke_path_aa` (or the gradient
variants). What the primitives can't express directly — custom
outlines, donuts with Bezier-curved edges, anything built up
programmatically rather than picked from a fixed shape list. See
`examples/path.mojo`, `examples/polygon.mojo`.

**Text** (`canvas_mojo/text/render.mojo`) — `draw_text`/
`measure_text`/`measure_text_block`. Resolves a family/style to a real
font file via `libfontconfig`
(`text/font_discovery.mojo`, cached per-caller by `text/font_cache.mojo`),
parses it natively (`text/ttf.mojo`, no FreeType), and rasterizes each
glyph outline through the same `fill_path_aa` the Path API itself
uses — text is a `Path` consumer, not a fourth, separate drawing
mechanism. See `examples/text.mojo`.

`LinearGradient`/`RadialGradient` (`canvas_mojo/gradient.mojo`) aren't
a fourth path either — they're a fill *source* the primitives
(`fill_rect_gradient`, `fill_rect_radial_gradient`) and Path
(`fill_path_gradient`, `fill_path_radial_gradient`) both accept in
place of a flat `Color`. See `examples/gradient.mojo`.

## Getting your work out

`Canvas` → `write_png`/`write_bmp` (`canvas_mojo/io/png.mojo`/`bmp.mojo`)
writes a file; `read_png` reads one back into a fresh `Canvas`, useful
for round-trip tests or loading a reference image. See
`examples/png_output.mojo`.

`SvgCanvas` → `.to_string()` returns the accumulated SVG markup
directly — write it to a `.svg` file yourself, or hand it to whatever
embeds it.
