# Checkerboard

NinoCut MainFX effect `com.themikudev.mainfx.checkerboard` (After Effects 27.0.1 Generate, catalog `fx-native-checkerboard`).

Creates a checkerboard pattern of rectangles, half of which are transparent. The colored rectangles are filled with **Color** at **Opacity**; the other half stay transparent. **Blending Mode** `None` renders only the checkerboard pattern, while every other mode composites the pattern over the original layer.

## Behavior

- **Pattern origin:** `anchor` is a normalized vec2 (0..1 = layer width/height), converted to `anchor * (width, height)` in pixel coordinates. The cell whose top-left corner sits at the Anchor (extending right and down) is colored, and colored/transparent cells alternate in both directions. Moving Anchor offsets the whole pattern.
- **Cell size (Size From):**
  - `Corner Point`: `cell_w = |corner.x - anchor.x| * width`, `cell_h = |corner.y - anchor.y| * height`.
  - `Width Slider` (default): `cell_w = cell_h = width` (square cells).
  - `Width & Height Sliders`: `cell_w = width`, `cell_h = height` (rectangular cells).
  - Degenerate cells (for example Corner equal to Anchor) are clamped to a minimum of 1 px so the pattern stays finite.
- **Feather:** `feather` is the width in pixels of the soft transition band centered on every rectangle edge. The shader computes the exact box average of the sharp checkerboard over a `feather x feather` pixel box: in 1D, the parity square wave `w(t) = +1` on even cells and `-1` on odd cells is averaged over the interval `[t - L/2, t + L/2]` (`L = feather / cell size`) using the antiderivative of `w`; the 2D coverage is `f_u * f_v + (1 - f_u) * (1 - f_v)` where `f = 0.5 + 0.5 * avg(w)`. With `feather = 0` the pattern is a hard-edged checkerboard; coverage always stays within 0..1, even when Feather is larger than a cell.
- **Color and Opacity:** pattern alpha is `coverage * opacity / 100`; pattern color is `Color.rgb` (straight, clamped to 0..1; the color alpha component is ignored). Pattern pixels are stored premultiplied.
- **Blending Mode:**
  - `None`: output is the premultiplied pattern only (`r,g,b = Color.rgb * alpha`, `a = alpha`); transparent cells are fully transparent.
  - `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`: the pattern (top, straight color `Cs`, alpha `as`) is composited over the original premultiplied source (backdrop `Cb`, alpha `ab`) per channel:
    `co = as*Cs*(1-ab) + src_premult*(1-as) + as*ab*B(Cb, Cs)`, `ao = as + ab*(1-as)`.
    Blend functions `B`: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`. Backdrop straight color is recovered as `src_premult / max(alpha, 1e-5)`.
- **Output:** RGBA8, same dimensions as the source, premultiplied alpha, clamped to 0..1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| anchor | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Point of origin of the checkerboard pattern in normalized layer coordinates (0..1 = layer width/height). Moving it offsets the pattern. |
| size_from | enum | "Width Slider" | Corner Point, Width Slider, Width & Height Sliders | How rectangle dimensions are chosen: Corner Point uses the rectangle spanned by Anchor and Corner; Width Slider makes square rectangles equal to Width; Width & Height Sliders uses Width for width and Height for height. |
| corner | vec2 | [0.75,0.75] | normalized vec2 (0..1 = layer) | Opposite corner paired with Anchor when Size From is Corner Point. Rectangle width/height are /Corner - Anchor/ scaled by layer width/height. |
| width | float | 64 | 1..4096 (px) | Rectangle width in pixels. Also used as rectangle height when Size From is Width Slider. |
| height | float | 64 | 1..4096 (px) | Rectangle height in pixels when Size From is Width & Height Sliders. |
| feather | float | 0 | 0..512 (px) | Width in pixels of the soft transition band centered on rectangle edges; 0 gives hard edges. |
| color | color | "#ffffff" | color | Color of the nontransparent rectangles. |
| opacity | float | 100 | 0..100 (percent) | Opacity of the colored rectangles (0..100). |
| blending_mode | enum | "None" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated pattern. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite it over the original layer using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| classic_checker | 64 px white squares rendered on transparent (effect defaults). | anchor=[0.5,0.5], size_from="Width Slider", width=64, height=64, feather=0, color="#ffffff", opacity=100, blending_mode="None" |
| soft_pastel | Large feathered pastel rectangles on transparent. | size_from="Width Slider", width=80, height=80, feather=12, color="#ffd6e7", opacity=85, blending_mode="None" |
| white_overlay | Fine translucent white checker composited normally over the source. | size_from="Width Slider", width=32, height=32, feather=0, color="#ffffff", opacity=25, blending_mode="Normal" |
| multiply_dark | Dark checker pattern multiplied over the source. | size_from="Width Slider", width=48, height=48, feather=0, color="#404040", opacity=60, blending_mode="Multiply" |
| cyan_corner_screen | Resolution-relative cyan checker screened over the source. | anchor=[0.5,0.5], size_from="Corner Point", corner=[0.5625,0.5625], feather=4, color="#66e0ff", opacity=50, blending_mode="Screen" |
| brick_rows | Wide rectangular 96x32 px bricks with a 2 px feather. | size_from="Width & Height Sliders", width=96, height=32, feather=2, color="#ffffff", opacity=100, blending_mode="None" |

## Defaults and fidelity notes

Adobe's Generate effects page documents the controls and describes `None` as the default Blending Mode, but does not publish numeric defaults, slider ranges, or the exact feather kernel. NinoCut therefore uses documented defaults: Anchor `[0.5, 0.5]`, Size From `Width Slider`, Corner `[0.75, 0.75]`, Width/Height `64 px`, Feather `0 px`, Color `#ffffff`, Opacity `100`, Blending Mode `None`; Feather is implemented as an exact box average over the pattern edges. The original is 8-bpc only; NinoCut declares RGBA8 premultiplied output, and the effect is a single analytic shader with no loops or extra passes.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.checkerboard `
  --effect-params '{"color":"#ffd6e7","width":80,"height":80,"feather":12}' `
  --session-id <ID> --json
```

Animate Opacity or Anchor with keyframes:

```json
{"opacity":{"keyframes":[{"frame":0,"value":0},{"frame":30,"value":100}],"interpolation":"ease"}}
```
