# Bezier Warp

NinoCut MainFX effect `com.themikudev.mainfx.bezier_warp` (After Effects 27.0.1 Distort, native Bezier Warp, catalog `fx-native-bezier-warp`).

Bezier Warp reshapes a layer with a closed boundary made of four cubic Bezier segments. Each segment is controlled by two corner vertices and two tangent handles; twelve normalized vec2 parameters describe the four vertices and eight tangents. The interior is approximated with a transfinite (Coons) boundary blend and inverted per output pixel with a fixed 6-step Newton solver, then the premultiplied source RGBA is sampled bilinearly. Output is `rgba8`, same dimensions.

## Formula (explicit NinoCut definition)

All control points are normalized layer coordinates: `(0,0)` is the top-left source pixel and `(1,1)` is the bottom-right source pixel. Values outside 0..1 are permitted so tangents can pull edges beyond the layer. A cubic Bezier segment with control points `P0, P1, P2, P3` is `C(t) = (1-t)^3 P0 + 3(1-t)^2 t P1 + 3(1-t) t^2 P2 + t^3 P3`.

The four boundary curves are:

- **Top** `T(u)`: `top_left`, `top_left_out`, `top_right_in`, `top_right`.
- **Right** `R(v)`: `top_right`, `top_right_out`, `bottom_right_in`, `bottom_right`.
- **Bottom** `B(u)` (reversed to run left-to-right): `bottom_left`, `bottom_left_in`, `bottom_right_out`, `bottom_right`. The documented bottom segment runs Bottom Right to Bottom Left, so its first handle is `bottom_right_out` and its second is `bottom_left_in`.
- **Left** `L(v)`: `top_left`, `top_left_in`, `bottom_left_out`, `bottom_left`. The documented left segment runs Bottom Left to Top Left, so its first handle is `bottom_left_out` and its second is `top_left_in`.

**Interior approximation (Coons patch).** NinoCut maps the unit square `(u,v)` to the layer with the transfinite boundary blend

`S(u,v) = (1-v) T(u) + v B(u) + (1-u) L(v) + u R(v) - [(1-u)(1-v) TL + u(1-v) TR + (1-u)v BL + uv BR]`

where `TL, TR, BL, BR` are the four vertex positions. This reproduces all four cubic boundary curves exactly and reduces to `S(u,v) = (u,v)` for the default straight edges. It is a deterministic NinoCut approximation of Adobe's undocumented internal Bezier Warp mesh, not a claim about Adobe's algorithm.

**Inverse mapping.** For output pixel `(x,y)`, normalized target `p = (x/(width-1), y/(height-1))`. Starting from `(u,v) = (p.x,p.y)`, the shader runs exactly **6 Newton iterations** on `S(u,v) - p = 0` using the analytic 2x2 Jacobian of the Coons formula. Each update is `[du,dv] = J^-1 [Sx-px, Sy-py]`; if `|det(J)| <= 1e-8` the update is skipped, and after every update `u,v` are clamped to `[-1,2]` to cap divergence. After 6 iterations, if `u,v` are within `[-0.0005, 1.0005]`, they are clamped to 0..1 and the source is sampled at `(u*(width-1), v*(height-1))`. Otherwise the output pixel is transparent `(0,0,0,0)`.

**Sampling.** One bilinear tap of premultiplied RGBA per pixel using clamped edge addressing. RGB and alpha warp together. No extra passes, blur, lighting, or color changes.

## Defaults and limits (NinoCut choices)

Adobe documents four segments with three points each (a vertex and two tangents) and mentions a high-quality setting, but does not publish control names, defaults, ranges, or the internal mesh algorithm. NinoCut uses 4 shared corner vertices plus 8 tangent handles (12 control points total). Defaults are the unit square with uniform (linear-parameter) tangents at 1/3 and 2/3: vertices `[0,0], [1,0], [1,1], [0,1]`; top tangents `[0.33333334,0], [0.6666667,0]`; right tangents `[1,0.33333334], [1,0.6666667]`; bottom tangents (in Bottom Right to Bottom Left order) `[0.6666667,1], [0.33333334,1]`; left tangents (in Bottom Left to Top Left order) `[0,0.6666667], [0,0.33333334]`. These 1/3 and 2/3 handle positions make every straight boundary cubic uniformly parameterized (`C(t) = P0 + t(P3-P0)`), so the default Coons patch is the exact identity rather than an eased squeeze. All twelve vec2 parameters are normalized and keyframeable. Limits: 6 fixed Newton iterations, one bilinear tap per pixel, no supersampling/antialiasing, unit-square sampling domain only.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| top_left | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Top-left boundary vertex in normalized layer coordinates (0..1; values outside 0..1 are allowed). Shared by the top and left Bezier segments. |
| top_left_out | vec2 | [0.33333334,0] | normalized vec2 (0..1 = layer) | Outgoing tangent handle from Top Left along the top edge (first cubic control point toward Top Right). |
| top_right_in | vec2 | [0.6666667,0] | normalized vec2 (0..1 = layer) | Incoming tangent handle at Top Right for the top edge (second cubic control point of the top segment). |
| top_right | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Top-right boundary vertex in normalized layer coordinates. Shared by the top and right Bezier segments. |
| top_right_out | vec2 | [1,0.33333334] | normalized vec2 (0..1 = layer) | Outgoing tangent handle from Top Right along the right edge (first cubic control point toward Bottom Right). |
| bottom_right_in | vec2 | [1,0.6666667] | normalized vec2 (0..1 = layer) | Incoming tangent handle at Bottom Right for the right edge (second cubic control point of the right segment). |
| bottom_right | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Bottom-right boundary vertex in normalized layer coordinates. Shared by the right and bottom Bezier segments. |
| bottom_right_out | vec2 | [0.6666667,1] | normalized vec2 (0..1 = layer) | Outgoing tangent handle from Bottom Right along the bottom edge toward Bottom Left (first cubic control point of the Bottom Right to Bottom Left segment). |
| bottom_left_in | vec2 | [0.33333334,1] | normalized vec2 (0..1 = layer) | Incoming tangent handle at Bottom Left for the bottom edge (second cubic control point of the Bottom Right to Bottom Left segment). |
| bottom_left | vec2 | [0,1] | normalized vec2 (0..1 = layer) | Bottom-left boundary vertex in normalized layer coordinates. Shared by the bottom and left Bezier segments. |
| bottom_left_out | vec2 | [0,0.6666667] | normalized vec2 (0..1 = layer) | Outgoing tangent handle from Bottom Left along the left edge toward Top Left (first cubic control point of the Bottom Left to Top Left segment). |
| top_left_in | vec2 | [0,0.33333334] | normalized vec2 (0..1 = layer) | Incoming tangent handle at Top Left for the left edge (second cubic control point of the Bottom Left to Top Left segment). |

## Presets

| Preset | Description |
| --- | --- |
| identity | All 12 control points at their straight-edge defaults: the layer is unchanged. |
| flag_wave | Wavy top and bottom edges with inward-pulled side tangents, like fabric pinned at four corners. |
| pillow | Corners stay fixed while all eight tangents bow outward, magnifying the center and clipping the swollen edges. |
| pinch | Corners stay fixed while all eight tangents pull inward, pinching the edges toward the center and leaving transparent corners. |
| curved_label | Tilted, gently S-curved patch with all four vertices inset, resembling a label wrapped around a curved surface. |

## Notes and limitations

- Defaults are exact identity: with straight edges the Coons patch is `S(u,v)=(u,v)` and Newton converges at iteration 0 (samples at the output pixel's normalized coordinate).
- Self-intersecting, folded, or extremely curved boundary configurations may have multiple solutions or diverge; the fixed 6-iteration cap, determinant guard, and `[-1,2]` clamp keep the shader bounded, and unresolved pixels become transparent instead of hanging.
- Because the output stays in the source layer's dimensions, content pulled outside 0..1 is clipped (transparent) and the layer never grows. The Coons interior can differ from Adobe's spline warp for strongly non-planar interior regions.
- All twelve vertices/tangents are animatable; keep intermediate keyframe geometry moderate so the 6-step Newton iteration stays in its basin of convergence. The shader has a single pass and one bilinear lookup per pixel.
