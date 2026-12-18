# Grid

NinoCut MainFX effect `com.themikudev.mainfx.grid` (After Effects 27.0.1 Generate, catalog `fx-native-grid`).

Creates a customizable grid of rectangular cells: colored lines of a given **Border** thickness with optional **Feather** softness, or, with **Invert Grid**, filled cells separated by transparent gaps. `Blending Mode` `None` renders only the grid; every other mode composites the grid over the original layer. A Border of 0 hides the grid.

## Behavior

- **Pattern origin:** `anchor` is a normalized vec2 (0..1 = layer width/height), converted to `anchor * (width, height)` in pixels. Vertical grid lines sit at `anchor_x + k * cell_w` and horizontal grid lines at `anchor_y + k * cell_h` for integer `k`; the anchor therefore lies on a line intersection, and moving Anchor offsets the pattern.
- **Cell size (Size From):**
  - `Corner Point`: `cell_w = |corner.x - anchor.x| * width`, `cell_h = |corner.y - anchor.y| * height`.
  - `Width Slider` (default): `cell_w = cell_h = width` (square cells).
  - `Width & Height Sliders`: `cell_w = width`, `cell_h = height`.
  - Degenerate cells are clamped to a minimum of 1 px.
- **Border and line distance:** `dx` and `dy` are the pixel distances from the current pixel to the nearest vertical and horizontal grid line (`|mod(coord - anchor + cell/2, cell) - cell/2|`). With `border = B` and `b = B / 2`, a crisp line covers the band `[-b, b]` around the line center. If `B <= 0` (or `clamp(border, 0, 4096)` is 0) all line coverage is 0 and the grid disappears.
- **Feather:** `feather = F` px gives a linear ramp centered on the nominal border edge. For `F > 0`, `cov_x = clamp((b + F/2 - dx) / F, 0, 1)` and `cov_y = clamp((b + F/2 - dy) / F, 0, 1)`. For `F = 0`, coverage is the exact pixel-box overlap of the line band: `cov_x = clamp(min(b, dx + 0.5) - max(-b, dx - 0.5), 0, 1)` and the same for y, which anti-aliases fractional and sub-pixel borders. Raw grid coverage is `raw = max(cov_x, cov_y)`, so line intersections stay at full coverage. When Feather is wider than a thin line its peak coverage is reduced smoothly rather than clipped.
- **Invert Grid:** coverage is `cov = invert ? 1 - raw : raw`. Inverted grids keep filled cells opaque and cut transparent gaps where the lines were. With Border 0 and Invert Grid on, `raw = 0` so the whole layer is filled with Color at Opacity.
- **Color, Opacity, Blending:** pattern alpha is `cov * opacity / 100` (clamped 0..1) and pattern color is `Color.rgb` (straight, clamped 0..1; color alpha ignored), premultiplied for compositing.
  - `None`: output is the premultiplied grid only; outside the lines (or inside the gaps when inverted) the pixel is fully transparent.
  - `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`: grid (top, straight color `Cs`, alpha `as`) over original premultiplied source (backdrop `Cb`, alpha `ab`) per channel:
    `co = as*Cs*(1-ab) + src_premult*(1-as) + as*ab*B(Cb, Cs)`, `ao = as + ab*(1-as)`.
    Blend functions `B`: Normal `Cs`; Add `min(1, Cb+Cs)`; Screen `Cb+Cs-Cb*Cs`; Multiply `Cb*Cs`; Overlay `Cb<0.5 ? 2*Cb*Cs : 1-2*(1-Cb)*(1-Cs)`; Darken `min(Cb,Cs)`; Lighten `max(Cb,Cs)`. Backdrop straight color is `src_premult / max(alpha, 1e-5)`. With Border 0 (coverage 0) non-None modes return the original layer unchanged.
- **Output:** RGBA8, same dimensions as the source, premultiplied alpha, clamped to 0..1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| anchor | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Point of origin of the grid pattern in normalized layer coordinates (0..1 = layer width/height). Grid lines pass through this point; moving it offsets the pattern. |
| size_from | enum | "Width Slider" | Corner Point, Width Slider, Width & Height Sliders | How cell dimensions are chosen: Corner Point uses the rectangle spanned by Anchor and Corner; Width Slider makes square cells equal to Width; Width & Height Sliders uses Width for cell width and Height for cell height. |
| corner | vec2 | [0.75,0.75] | normalized vec2 (0..1 = layer) | Opposite corner paired with Anchor when Size From is Corner Point. Cell width/height are /Corner - Anchor/ scaled by layer width/height. |
| width | float | 64 | 1..4096 (px) | Cell width in pixels. Also used as cell height when Size From is Width Slider. |
| height | float | 64 | 1..4096 (px) | Cell height in pixels when Size From is Width & Height Sliders. |
| border | float | 2 | 0..512 (px) | Thickness of the grid lines in pixels; 0 hides the grid (coverage 0). |
| feather | float | 0 | 0..512 (px) | Softness of the grid lines: width in pixels of the linear ramp centered on each border edge; 0 gives hard edges. |
| invert_grid | bool | false | bool | Inverts the transparent and opaque areas of the grid: cells become opaque and lines transparent. With Border 0 the whole layer becomes opaque. |
| color | color | "#ffffff" | color | Color of the grid lines (or of the filled cells when Invert Grid is on). |
| opacity | float | 100 | 0..100 (percent) | Opacity of the grid (0..100). |
| blending_mode | enum | "None" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | None renders only the generated pattern. Normal, Add, Screen, Multiply, Overlay, Darken and Lighten composite it over the original layer using Timeline-style blending. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| white_grid | 64 px square cells with 2 px white lines on transparent (effect defaults). | anchor=[0.5,0.5], size_from="Width Slider", width=64, height=64, border=2, feather=0, invert_grid=false, color="#ffffff", opacity=100, blending_mode="None" |
| thin_overlay | 1 px translucent white lines composited normally over the source. | size_from="Width Slider", width=80, height=80, border=1, feather=0, invert_grid=false, color="#ffffff", opacity=35, blending_mode="Normal" |
| blueprint | Cyan 40 px grid screened over the source. | anchor=[0.5,0.5], size_from="Width Slider", width=40, height=40, border=1, feather=0, invert_grid=false, color="#7fd4ff", opacity=75, blending_mode="Screen" |
| soft_matte | Soft feathered 4 px white lines for use as a matte. | size_from="Width Slider", width=64, height=64, border=4, feather=6, invert_grid=false, color="#ffffff", opacity=100, blending_mode="None" |
| inverted_cells | Opaque 120x60 px cells with transparent 6 px gaps (Invert Grid). | size_from="Width & Height Sliders", width=120, height=60, border=6, feather=0, invert_grid=true, color="#ffffff", opacity=100, blending_mode="None" |
| multiply_lines | Black grid lines multiplied over the source. | size_from="Width Slider", width=50, height=50, border=2, feather=0, invert_grid=false, color="#000000", opacity=60, blending_mode="Multiply" |

## Defaults and fidelity notes

Adobe's Generate effects page documents the controls, states that Blending Mode `None` is the default and that Border 0 hides the grid, but does not publish numeric defaults, slider ranges, or exact feather/border formulas. NinoCut therefore uses documented defaults: Anchor `[0.5, 0.5]`, Size From `Width Slider`, Corner `[0.75, 0.75]`, Width/Height `64 px`, Border `2 px`, Feather `0 px`, Invert Grid off, Color `#ffffff`, Opacity `100`, Blending Mode `None`. At Feather 0 borders use exact pixel-box anti-aliasing (matching Adobe's note that border anti-aliasing may make visible thickness vary); Feather produces a symmetric linear ramp around each border edge. Output is RGBA8 premultiplied and the shader is a single analytic pass with no loops.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.grid `
  --effect-params '{"width":80,"height":80,"border":1,"color":"#7fd4ff","opacity":75,"blending_mode":"Screen"}' `
  --session-id <ID> --json
```

Animate Border or Anchor with keyframes:

```json
{"border":{"keyframes":[{"frame":0,"value":0},{"frame":20,"value":4}],"interpolation":"ease"}}
```
