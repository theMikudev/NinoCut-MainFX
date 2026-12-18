# CC Page Turn

NinoCut MainFX effect `com.themikudev.mainfx.cc_page_turn` (After Effects 27.0.1 Distort -> Cycore -> CC Page Turn). Single-source effect with an optional **`back`** image input (`--effect-input back=<path>`). Premultiplied RGBA8 in/out.

## Behavior and formulas

All geometry is computed per pixel in layer pixel coordinates (pixel centers at integers 0..width-1 / 0..height-1); the shader is closed-form with no loops.

- **Fold control point**: `P = (fold_position.x*(width-1), fold_position.y*(height-1))`.
- **Fold line and normal `n`** (pointing toward the lifted/emptied side):
  - **Classic UI**: the fold line passes through `P` with `n = (cos(radians(fold_direction)), sin(radians(fold_direction)))`. Default `fold_position = [1, 0]` (top-right pixel) and `fold_direction = -60` puts the whole page on the intact side (no fold). Moving Fold Position across the layer sweeps the fold line and turns the page.
  - **Corner modes** (Top Left / Top Right / Bottom Left / Bottom Right Corner): the chosen corner `C` is treated as the dragged corner and `Fold Position` as its target; `Fold Direction` is ignored (as documented). Fold line passes through the midpoint `M = (C + P)/2` with `n = unit(C - P)`; `P = C` gives an unturned page, moving `P` away peels corner `C`.
- **Signed distance** `s = (p - fold_origin)·n` (fold_origin is `P` in Classic UI, `M` in corner modes); `tau = (p - fold_origin)·tvec` along the fold line with `tvec = (-ny, nx)`. Pixels with `s > 0` are on the lifted side: the page is gone there and the output is transparent.
- **Intact side** `t = -s > 0` keeps the flat front page `source(x, y)`. `Umax` = maximum of `(corner - fold_origin)·n` over the four layer corners: the extent of the page portion being folded. If `Umax <= 0` the page is completely unturned (no fold, no flap, no shadow), which makes the default top-right fold point exact source.
- **Cylindrical curl** of radius `r = clamp(fold_radius, 0, 400)` pixels. The folded page is mapped from its original coordinate `u` (measured along `n` from the fold line into the lifted side) back onto the intact side by a page-curl roll:
  - If `t < 2r` (curl region, arc length `u = r*alpha`): `cos(alpha) = clamp(1 - t/r, -1, 1)`, `u = r * acos(cos(alpha))`. At `t = 0` the page is tangent at the fold line; at `t = 2r` it wraps a half cylinder (`u = pi*r`) and touches the flat side again.
  - If `t >= 2r` (flat folded-over part): `u = t + (pi - 2)*r`.
  - For `r < 0.5` the fold is pure flat reflection `u = t`.
  - The flap pixel comes from original coordinate `orig = fold_origin + n*u + tvec*tau` (mirrored across the fold line), valid while `u <= Umax` and `orig` lies inside the page. The flap's outer edge lands on the flat side at `t_edge = Umax` (r < 0.5), `r*(1 - cos(Umax/r))` when `Umax <= pi*r`, otherwise `Umax - (pi - 2)*r`.
- **Back side content**: bilinear sample of the optional `back` image at `clamp(orig)`. If the sampled pixel is opaque/content (`a > 0.002` or RGB sum > 0.002) the back is that premultiplied sample times `back_opacity/100`; otherwise (including when no `back` input is supplied) the back is `Paper Color` premultiplied times `back_opacity/100`.
- **Shading**: light unit vector in the (tvec, z) plane: in-plane component `lt = L·tvec` from `light_direction`, `lz = 0.65`, normalized to `(ltn, lzn)`. Curl normal at angle alpha is `(-cos(alpha), sin(alpha))`: `diffuse_curl = max(0, -cos(alpha)*ltn + sin(alpha)*lzn)`; flat folded-over part uses `diffuse_flat = lzn`. `shade = clamp(0.62 + 0.55*diffuse + 0.16*curl*pow(sin(alpha), 4), 0.45, 1.35)` multiplies back RGB (alpha is not shaded).
- **Shadow** on the flat front page (RGB multiplied, alpha unchanged): `shadow_opacity/100 * 0.72 * clamp(Umax, 0, 1)` darkening with width `sw = 4 + 0.9*r` pixels. Full/Backside: shadow fades out from `t_edge` to `t_edge + sw` (visible on the front just outside the flap edge). Frontside: shadow fades from the fold line `t = 0` to `max(t_edge, 2r) + sw`. No shadow when `Umax <= 0.01`.
- **Coverage and composition** (premultiplied RGBA):
  - side coverage `cov_side = clamp(t + 0.5, 0, 1)`;
  - flap coverage `cov_flap = cov_side * clamp(Umax - u + 0.5, 0, 1) * clamp(Umax, 0, 1) * insideAA(orig)`, with one-pixel analytic fringe inside the page bounds `[-0.5, width-0.5] x [-0.5, height-0.5]`;
  - **Full**: `out = back*shade*cov_flap + front*shadow*cov_side*(1 - cov_flap)`.
  - **Frontside**: `out = front*shadow*cov_side` (no back flap; underlying flat front remains under the fold).
  - **Backside**: `out = back*shade*cov_flap` (only the folded-over back side).

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Flat front page layer that gets peeled and curled. |
| back | image | no | Optional Back Page image shown on the folded-over back side (`--effect-input back=<path>`). Omitted or transparent pixels fall back to Paper Color. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| controls | enum | "Classic UI" | Classic UI, Top Left Corner, Top Right Corner, Bottom Left Corner, Bottom Right Corner | Classic UI places the fold line through Fold Position oriented by Fold Direction. A corner option makes Fold Position act as the dragged position of that corner: the fold line is the perpendicular bisector between the corner and Fold Position (Fold Direction is ignored). |
| fold_position | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Normalized fold control point (0..1 across the layer). Classic UI: point on the fold line; default (1, 0) = top-right corner gives an unturned page with Fold Direction -60. Corner modes: dragged corner target; equal to the corner means unturned. Animate it to turn the page. |
| fold_direction | float | -60 | -360..360 (degrees) | Orientation (degrees) of the fold-line normal pointing toward the lifted/emptied side; only used with Classic UI. Animation and controls: Fold Direction (Supervised). |
| fold_radius | float | 40 | 0..400 (pixels) | Radius of the cylindrical curl at the fold edge. Lower values give a sharper fold, higher values a rounder, wider curl (0..0.5 px behaves as a pure flat reflection). |
| light_direction | float | 135 | -360..360 (degrees) | Direction from which light strikes the backside curl in screen space (0 = +x right, 90 = +y down); drives diffuse shading and the specular curl highlight. |
| render | enum | "Full" | Full, Frontside, Backside | Which page sides to render: Full (front page plus folded back side), Frontside only (remaining flat front page), or Backside only (folded-over back side), for splitting the turn around another layer. |
| back_opacity | float | 100 | 0..100 (percent) | Opacity of the back side (Back Page image or Paper Color). 100% is fully opaque, 0% fully transparent. |
| paper_color | color | "#ffffff" | color | Color of the page back side wherever no Back Page image pixel is available (for example when no back input is supplied). |
| shadow_opacity | float | 55 | 0..100 (percent) | NinoCut helper: strength of the soft shadow cast by the curl onto the flat front page. |

## Presets
- **classic_start**: Default unturned page (fold point at the top-right corner, fold direction -60, full render).
- **classic_quarter**: About a quarter turned with a 36 px cylindrical curl.
- **classic_half**: Halfway page turn with a rounder 44 px curl.
- **corner_peel**: Bottom Right Corner control mode peeling the bottom-right corner toward (0.4, 0.4) with a tighter 30 px curl.
- **top_left_paper**: Top Left Corner peel with warm paper-tinted, slightly transparent back side.
- **frontside_only**: Frontside-only render halfway through the turn, with stronger curl shadow on the flat page.
- **backside_only**: Backside-only render halfway through the turn with 90% back opacity.
- **paper_sharp**: Sharp 4 px fold halfway across with a cream paper back (useful without a back input).

## Notes, defaults and approximations
The CycoreFX HD 1.8.9 manual documents Controls (Classic UI plus four corner modes), Fold Position (animated X, Y completion point; default -60 deg fold direction in its example), Fold Direction (Supervised), Fold Radius, Light Direction, Render (Full, Frontside, Backside), Back Page (Supervised, layer or None), Back Opacity (Supervised) and Paper Color (Supervised), but no numeric defaults, ranges or curl algorithm. NinoCut defaults: Controls Classic UI, Fold Position (1, 0), Fold Direction -60 deg, Fold Radius 40 px, Light Direction 135 deg, Render Full, Back Opacity 100%, Paper Color #ffffff, Shadow Opacity 55%.

Approximations and differences: the AE layer pop-up for Back Page is the optional NinoCut `back` image input (drop it or leave pixels transparent to use Paper Color); the manual's remark that Back Opacity / Paper Color are disabled in some Render modes is not enforced (they are always available and Backside-only rendering honours them). Corner controls implement the control point as a corner-drag perpendicular-bisector fold line rather than AE's exact UI mapping. The cylindrical roll with flat-over flap, bilinear clamped sampling, directional backside shading, specular highlight and cast shadow are a simplified closed-form page-curl model, not Cycore's internal algorithm. Fold Direction is ignored in corner modes exactly as documented. Ranges: Fold Position 0..1, Fold Direction and Light Direction -360..360 deg, Fold Radius 0..400 px, Back Opacity and Shadow Opacity 0..100. Fuel: 4 nearest source channel samples and 4 bilinear back channel samples per pixel plus a constant amount of trigonometry; no loops.