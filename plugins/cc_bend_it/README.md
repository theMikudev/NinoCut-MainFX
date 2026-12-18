# CC Bend It

NinoCut MainFX effect `com.themikudev.mainfx.cc_bend_it` (After Effects 27.0.1 Distort, Cycore CC Bend It, catalog `fx-native-cc-bend-it`).

CC Bend It bends the layer as a true circular arc between two reference points, Start (pivot) and End. Bend sets the signed total arc angle, Render Prestart chooses how the area before Start is treated (None, Static, Bend, Mirror), and Distort chooses how the area beyond End is treated (Legal, Extended). Output is `rgba8`, same dimensions, premultiplied RGBA sampled bilinearly with clamped edges inside the layer.

## Formula (explicit NinoCut definition)

Normalized control points are converted to pixel coordinates as `S = (start.x*(W-1), start.y*(H-1))` and `E = (end.x*(W-1), end.y*(H-1))`. Let `L = |E-S|`, `t = (E-S)/L`, `n = (-t.y, t.x)`, and for an output pixel `p` let `X = (p-S)·t`, `Y = (p-S)·n`. Let `theta = radians(clamp(Bend, -180, 180))`, `R = L/theta`, and `L = 0.001` only for safe division when Start = End. If `|E-S| <= 0.0001` the mapping is the straight identity.

**Forward arc model.** Source points are written in the local axis frame as `(a,b)`: `a` is signed distance along `t` (Start at a = 0, End at a = L) and `b` is signed offset along `n`. For any `a`, the central angle is `phi = theta*a/L = a/R`, and the arc maps

`F(a,b) = S + t * [(R-b) sin(phi)] + n * [R - (R-b) cos(phi)]`.

At `b = 0` this is a circular arc of radius `|R|` and total angle `theta`; positive Bend curves toward `+n`, negative toward `-n`. For `b != 0`, the offset is carried along the rotated frame. In the straight limit `|theta| < 0.0005` rad, `F(a,b) = S + t*a + n*b`.

**Inverse arc mapping.** For `|theta| >= 0.0005` rad, compute `rho = hypot(X, R - Y)`, `psi = atan2(X, R - Y)`. For `theta > 0`, `phi = psi`; for `theta < 0`, `phi = wrap(psi + pi)` into `(-pi, pi]`. With `A = sign(R)*rho`, the source frame coordinates are `b = R - A` and `a = phi*L/theta`. This is a closed-form single-branch inverse of the non-folded radial strip (it assumes `R-b` has the same sign as `R`, i.e. the layer does not fold through the arc's center of curvature).

**Region rules (computed from the arc-inverse coordinate `a`; straight mode uses `a = X, b = Y`):**

- **Bent region `0 <= a <= L`:** always rendered. Source point `q = S + t*a + n*b`.
- **Before Start `a < 0` (Render Prestart):**
  - `None`: output is transparent.
  - `Static`: source is sampled unbent behind Start using `a_src = X, b_src = Y` (only when `X <= 0`).
  - `Bend`: the circular arc continues backward; `a_src = a, b_src = b` (negative `a` samples source content behind Start).
  - `Mirror`: the bent Start..End segment is mirrored across Start; for `-L <= a < 0`, `a_src = -a, b_src = b` (so the source content between Start and End appears reflected behind Start); farther back is transparent.
- **Beyond End `a > L` (Distort):**
  - `Legal`: output is transparent beyond End.
  - `Extended`: the arc continues beyond End; `a_src = a, b_src = b`, and rendering stops naturally where `a_src` leaves the source layer.

After choosing `(a_src, b_src)`, the source coordinate is `q = S + t*a_src + n*b_src`. If `q` lies within `[0, W-1] x [0, H-1]` (checked with a 0.0005 px tolerance and clamped to the layer before sampling) the premultiplied RGBA is sampled bilinearly (clamped addressing); otherwise the output pixel is transparent `(0,0,0,0)`.

## Defaults and limits (NinoCut choices)

Adobe/Cycore documents the controls and behaviors but not numeric defaults, Bend units/ranges, or alpha handling. NinoCut defaults: Bend `0` degrees, Start `[0.0, 0.5]`, End `[1.0, 0.5]`, Render Prestart `Static`, Distort `Legal`. Bend is defined as the signed circular arc angle in degrees, range `-180..180`, keyframeable; Start and End are keyframeable normalized vec2 coordinates. Defaults are identity: with Bend 0 and Start/End on the left/right edges, every source pixel has `a = X` in `[0, L]`. Limits: one pass, one bilinear tap per pixel, no iteration, no extra antialiasing, no shading/lighting controls (none are documented), and the single-branch arc inverse above.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| bend | float | 0 | -180..180 (degrees) | Signed bend angle in degrees. Positive bends toward the Start-to-End axis normal (counterclockwise in layer coordinates), negative bends the other way, 0 is straight; magnitude is capped at 180 degrees. |
| start | vec2 | [0,0.5] | normalized vec2 (0..1 = layer) | First reference point in normalized layer coordinates (0..1); pivot and start of the bent region (source distance 0 along the Start-to-End axis). |
| end | vec2 | [1,0.5] | normalized vec2 (0..1 = layer) | Second reference point in normalized layer coordinates (0..1); end of the bent region (source distance L = /End-Start/ along the axis). |
| render_prestart | enum | "Static" | None, Static, Bend, Mirror | How the region before Start is rendered: None hides it; Static keeps it unbent; Bend continues the circular bend backward; Mirror reflects the bent Start..End region across Start for one segment length. |
| distort | enum | "Legal" | Legal, Extended | How the region beyond End is rendered: Legal hides it; Extended continues the circular arc beyond End and renders source content there, clipped to the source layer bounds. |

## Presets

| Preset | Description |
| --- | --- |
| identity | Bend 0, Start at left middle, End at right middle: the layer is unchanged. |
| arch_up | Bend +60 degrees across the full layer; the arc curves upward with full height kept. |
| arch_down | Bend -60 degrees; the layer arches the opposite way. |
| strong_arc | Bend +90 degrees across the full layer for a quarter-circle bend. |
| prestart_none | Bend region starts at 30% width; the source before Start is hidden (Render Prestart None). |
| prestart_bend | Render Prestart Bend continues the circular arc backward into the region before Start. |
| prestart_mirror | Render Prestart Mirror reflects the bent Start..End segment across Start into the region before Start. |
| extended | End at 62% width with Distort Extended: the bend continues beyond End to the edge of the source layer. |

## Notes and limitations

- **Fold limit:** the inverse uses one arc branch and assumes `R-b` keeps the sign of `R`. If the layer is thick relative to the bend radius (for example a large Bend angle over a short Start-to-End span at high resolution/aspect), the inner side of the bend can pass through the center of curvature and folds are not solved with multiple branches. Presets are chosen to stay outside this folded regime at square 64x64 test size.
- **Seam at +/-180 degrees:** Bend extremes approach a half-circle and the inverse angle wraps at the +/-pi seam; the seam pixel behavior is a convention of the single-branch inverse.
- **Straight mode (`|Bend| < 0.03` degrees):** treated as a straight line, but Render Prestart None and Distort Legal still clip the source regions before Start and beyond End. With degenerate Start = End the effect falls back to exact identity.
- **Clipping:** the frame does not grow. Any mapped source point outside the source bounds becomes transparent; alpha is bent with RGB because all sampling is premultiplied RGBA.
