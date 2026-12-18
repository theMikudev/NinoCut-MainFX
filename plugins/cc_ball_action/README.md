# CC Ball Action

NinoCut MainFX effect `com.themikudev.mainfx.cc_ball_action` — a clean-room, single-pass remake of the documented After Effects 27.0.1 / CycoreFX HD 1.8.9 **CC Ball Action** effect (Simulation category, catalog `fx-native-cc-ball-action`), implemented only from public research notes and the public CycoreFX HD manual. No Cycore or Adobe source code, binaries or presets were used.

## Behavior
CC Ball Action transforms the source layer into a grid of shaded 3D balls. Only completely opaque source areas generate balls. Every ball samples its color from the source cell according to **Coloring**, can be pushed away in 3D by **Scatter** / **Scatter Motion**, displaced by source properties (**Displace** / **Displace Property**, including Z-axis, RGB and Spherize modes), twisted by **Twist Angle** / **Twist Property** and rotated around **Rotation Axis** by **Rotation**. Output is `rgba8`, same dimensions, premultiplied RGBA, on a transparent background where no ball covers a pixel.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Layer transformed into the ball array; its fully opaque areas generate balls and supply ball colors and property values. |

No extra inputs are declared.

## Formula (explicit NinoCut definition)

### Grid, coloring and opacity
- **Grid Spacing** `s` is in layer pixels (range 2..400). The source is partitioned into `ceil(W/s) * ceil(H/s)` square cells anchored at the top-left; cell `(ci, cj)` has center `C = ((ci + 0.5)*s, (cj + 0.5)*s)`.
- **Coloring** samples ball RGBA at `C` (premultiplied source, pixel centers at integer coordinates, clamped edges):
  - **Crisp**: one nearest tap at `C` (filter 0).
  - **Medium**: average of 4 bilinear taps at `C + (+/-0.25s, +/-0.25s)`.
  - **Smooth**: average of 5 bilinear taps: `C` plus `C + (+/-0.40s, +/-0.40s)`.
- **Opaque rule**: every tap of the active Coloring footprint must have alpha `>= 0.999`; otherwise the cell generates no ball. Medium/Smooth therefore drop more balls near transparency, as the manual notes. Ball color is the averaged RGB (alpha is 1 inside every ball). When the transform itself needs a source-derived property before the hit test (color-based twist, RGB displacement, or color-based Z displacement under a tilted array), that pre-sample uses a single nearest center tap with alpha >= 0.999; the full Coloring footprint is still validated after the pixel falls inside the ball, and its averaged RGB is the ball color.

### Ball geometry and shading
- Ball radius `R = 0.5 * s * BallSize/100` pixels (diameter equals Grid Spacing at 100%, range 1..300%).
- At a covered pixel, let `(dx, dy) = (x, y) - (Px, Py)`, `d2 = dx^2 + dy^2`. The ball covers the pixel when `d2 <= R^2`. Sphere normal Z is `nz = sqrt(max(0, 1 - d2/R^2))`.
- **Shading** `k = clamp(Shading, -100, 100)/100` gives edge factor `f = clamp(1 - k * (1 - nz), 0, 4)`. Positive Shading darkens toward the rim (f = 1 - k at the rim); negative Shading brightens toward the rim. `outRGB = clamp(ballRGB * f, 0, 1)`, `outA = 1`.

### Scatter and Scatter Motion
- Let `A = Scatter/100 * 0.5 * s` (0..0.5 cell) and per-cell hashes `h1=hash2(1.37ci+5.7, 2.11cj+3.1)`, `h2=hash2(2.23ci+11.3, 1.19cj+7.9)`, `h3=hash2(1.71ci+17.1, 2.53cj+13.7)`.
- Scatter offset before motion: spherical direction `phi = 2*pi*h1`, `cth = 2*h2 - 1`, `sth = sqrt(1-cth^2)`, `S0 = A * (sth*cos(phi), sth*sin(phi), cth)`.
- **Scatter Motion** (degrees) rotates `S0` around the normalized Rotation Axis vector by Rodrigues' formula. When Scatter is 0 the vector is zero, so Scatter Motion has no effect (documented behavior).
- `S` is added to the ball's source-plane position (x, y, 0).
### Displace
Let `s = Grid Spacing`, `d = clamp(Displace, 0, 200)/100 * s`, `u = (Cx - W/2)/(W/2)`, `v = (Cy - H/2)/(H/2)`, cell color `(cr, cg, cb)`, luma `Y = 0.2126cr + 0.7152cg + 0.0722cb`.
| Displace Property | Offset added before rotation |
| --- | --- |
| Red / Green / Blue | `z += (c - 0.5) * 2d` |
| Brightness | `z += (Y - 0.5) * 2d` |
| Saturation | `sat = (max(c) - min(c)) / max(max(c), 1e-4)`; `z += (sat - 0.5) * 2d` |
| Radius | `rp = clamp(hypot(u, v)/sqrt(2), 0, 1)` (0 center .. 1 corner); `z += (rp - 0.5) * 2d` |
| Diamond | `dp = clamp(1 - |u| - |v|, 0, 1)`; `z += (dp - 0.5) * 2d` |
| RGB | `x += (cr - 0.5)d`, `y += (cg - 0.5)d`, `z += (cb - 0.5)d` |
| Spherize | for `u^2 + v^2 < 1`: `z += 1.2 d sqrt(1 - u^2 - v^2)` (a hemisphere dome in Z; XY unchanged) |

### Twist
- Let `T = radians(Twist Angle)`, cell normalized coordinates `(nx, ny) = ((Cx - W/2)/(W/2), (Cy - H/2)/(H/2))`. Twist adds a rotation vector around the Rotation Axis with weight `w`:
| Twist Property | Weight w (clean-room rule) |
| --- | --- |
| X Axis | `nx` (signed twist growing along X) |
| Y Axis | `ny` |
| Center-X | `|nx|` (zero at vertical center line, grows outward) |
| Center-Y | `|ny|` |
| Radius | `max(0, 1 - hypot(nx, ny))` (strongest at center, vanishes at periphery) |
| Random | `hash2(1.31ci + 3.7, 1.73cj + 9.1) * 2 - 1` |
| Red / Green / Blue | `1 - channel` (least intense areas twist most) |
| Brightness | `1 - luma` (darkest areas twist most) |
| Diamond | `max(0, 1 - |nx| - |ny|)` |
| Rectangle | `max(0, 1 - max(|nx|, |ny|))` |
| Fast Top | special vector `(2*T*ny, 4*T*nx, 0)` (twists around X and Y, faster around Y) |
- For all properties except Fast Top the twist rotation vector is `T * w * (ax, ay, az)`; the total rotation vector is `R*(ax, ay, az) + twistVector` where `R = radians(Rotation)`.

### Rotation Axis, rotation and projection
- Axis vector `(ax, ay, az)`: X=(1,0,0), Y=(0,1,0), Z=(0,0,1), XY=(1,1,0), XZ=(1,0,1), YZ=(0,1,1), XYZ Axis=(1,1,1), X15Z Axis=(1,0,15), XY15Z Axis=(1,1,15). "15 times around Z" is literal in the rotation vector; these modes are very sensitive, as documented.
- Each ball's offset from layer center `V = (Cx - W/2 + Sx + Dx, Cy - H/2 + Sy + Dy, Sz + Dz)` is rotated by Rodrigues' formula with the total rotation vector. The rotated ball center projects orthographically to `(W/2 + V'x, H/2 + V'y)` with depth `Z = V'z`.
- **Depth resolve**: if several balls cover the pixel, the one with the largest Z is drawn (frontmost). Ties keep the first candidate found.

### Bounded inverse lookup
- The output pixel offset `(x - W/2, y - H/2, 0)` is inverse-rotated by the rotation vector estimated at the pixel (Rotation plus Twist weight evaluated at the pixel; source-color weights use the pixel's own source color; Random uses weight 0). The resulting source-plane position selects base grid cell `(floor((W/2 + p0x)/s), floor((H/2 + p0y)/s))`.
- The shader checks a square block of grid cells around that base cell (clipped to the layer grid) and forward-transforms each ball, so displacement, scatter and overlap are resolved against the pixel's final position. The block is 3x3 (9 candidates) when the conservative reach estimate fits: `reach = 0.5*BallSize/100 + 0.5*Scatter/100 + (RGB ? 0.5*Displace/100*(tilt ? 2 : 1) : 0) + (tilt && Z-displace ? Displace/100*(Spherize ? 1.2 : 1) : 0)` where `tilt` is true when Rotation has an X/Y axis component or Twist Angle is non-zero. The block expands to 5x5 (25 candidates) when Twist Angle is non-zero or `reach > 1`. Color-dependent Z displacement without tilt (Red/Green/Blue/Brightness/Saturation) affects only depth and is evaluated after a hit, so it does not force a wider search.
## Defaults and NinoCut choices
Adobe/Cycore documents the controls qualitatively and marks Grid Spacing, Ball Size, Scatter and Displace as "extended range", but publishes no numeric defaults, ranges, menu ordering beyond the manual text, or internal transform algorithm. NinoCut clean-room defaults: Grid Spacing 16 px, Ball Size 80%, Coloring Crisp, Shading 40%, Scatter 0%, Scatter Motion 0 degrees, Displace 0%, Displace Property Brightness, Twist Angle 0 degrees, Twist Property Radius, Rotation Axis Y, Rotation 0 degrees. Ranges: Grid Spacing 2..400 px, Ball Size 1..300%, Shading -100..100%, Scatter 0..100% (100% = 0.5 cell), Scatter Motion -3600..3600 degrees, Displace 0..200%, Twist Angle -3600..3600 degrees, Rotation -3600..3600 degrees. Twist Property options are exposed individually as X Axis, Y Axis, Center-X, Center-Y, Radius, Random, Red, Green, Blue, Brightness, Diamond, Rectangle, Fast Top (the manual groups "X Axis and Y Axis" and "Center-X and Center-Y" in prose).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| grid_spacing | float | 16 | 2..400 (px) | Grid cell size; higher = fewer, larger balls. |
| ball_size | float | 80 | 1..300 (% of grid spacing) | Ball diameter relative to Grid Spacing (100% = one cell). |
| coloring | enum | "Crisp" | Crisp, Medium, Smooth | Source sampling footprint: 1 nearest tap, 4 bilinear taps, or 5 bilinear taps; all taps must be fully opaque. |
| shading | float | 40 | -100..100 (percent) | Positive darkens balls toward the edge, negative brightens them; rim factor 1 - shading/100. |
| scatter | float | 0 | 0..100 (% of grid spacing; 100% = 0.5 cell) | Random 3D scatter amplitude away from each ball's grid position. |
| scatter_motion | float | 0 | -3600..3600 (degrees) | Rotates each scattered ball's scatter offset around its cell position; needs non-zero Scatter. |
| displace | float | 0 | 0..200 (% of grid spacing) | Amount of displacement from Displace Property. |
| displace_property | enum | "Brightness" | Red, Green, Blue, Brightness, Saturation, Radius, Diamond, RGB, Spherize | Property driving displacement; first seven move along Z, RGB moves X/Y/Z, Spherize warps into a Z dome. |
| twist_angle | float | 0 | -3600..3600 (degrees) | Twist rotation amount distributed by Twist Property. |
| twist_property | enum | "Radius" | X Axis, Y Axis, Center-X, Center-Y, Radius, Random, Red, Green, Blue, Brightness, Diamond, Rectangle, Fast Top | Rule that turns Twist Angle into a per-cell rotation weight. |
| rotation_axis | enum | "Y" | X, Y, Z, XY, XZ, YZ, XYZ Axis, X15Z Axis, XY15Z Axis | Single or combined rotation axis used by Rotation and Twist Angle (X15Z / XY15Z rotate 15x around Z). |
| rotation | float | 0 | -3600..3600 (degrees) | Rotates the whole ball array around Rotation Axis. |

## Alpha, color and color space
Input is premultiplied RGBA8. Only fully opaque source samples (alpha >= 0.999) generate a ball, matching the documented rule; transparent source regions produce transparent output. Ball RGB is sampled premultiplied (equal to straight color because alpha is 1), shaded, and written premultiplied with alpha 1 inside each projected sphere; uncovered pixels are (0,0,0,0). Only the frontmost covering ball contributes, so overlapping balls do not blend. No color-space conversion is applied; output channels are clamped to 0..1 and quantized to RGBA8.

## Limits and approximations
- **Bounded cell lookup**: 3x3 (9) or 5x5 (25) candidates per pixel, orthographic projection and a single deterministic Rodrigues rotation per ball. After Effects' composition-camera support is not applicable to a single-layer NinoCut effect, so the array is viewed orthographically head-on.
- **Twist inverse estimate**: the bounded 3x3/5x5 neighborhood is centered on the source position predicted by inverse-rotating the pixel with the local twist weight. Smooth twist fields (Radius, Center-X/Y, X Axis, Y Axis, Diamond, Rectangle, Red/Green/Blue/Brightness) localize well; extreme Random or Fast Top twists (and very large rotations with high X15Z/XY15Z sensitivity) can move a ball farther than the bounded window and drop it. Those settings are intentionally "chaotic / very sensitive" in the manual.
- **Ranges capped**: Scatter is capped at 0.5 Grid Spacing (100%), Displace at 200%, Grid Spacing at 2..400 px, Ball Size at 1..300%, angles at +/-3600 degrees. The manual's "extended range" is therefore larger than the NinoCut slider range; values are clamped. The 5x5 lookup covers radius up to 1.5 cells, scatter 0.5 cell or RGB displacement 0.5 cell individually; combined extremes (for example Ball Size 300% together with Scatter 100% and Displace 200% RGB) can reach beyond the two-cell window and drop balls at its boundary.
- **Sampling cost**: geometry-only transforms (the defaults and all presets) and non-tilted Z displacement sample the source only after a pixel falls inside a ball's projected disc: 1 (Crisp), 4 (Medium) or 5 (Smooth) footprint points, each checked for alpha then averaged per RGB channel. Color-dependent transforms that change XY or tilt (color-based twist with a non-zero angle, RGB displacement, or color Z displacement with X/Y rotation/twist) additionally pre-sample one nearest center tap per candidate (alpha + RGB). With 9 candidates (typical) or 25 (twist / large reach), all default and preset renders pass the 200M fuel budget at 64x64; no loops depend on image size.
- **Pixel edges**: ball silhouettes are hard (no anti-aliasing); shadows/highlights are not simulated beyond the documented radial Shading factor. Source samples outside the layer clamp to the edge pixel.

## Presets
- **classic_grid** — clean default grid of crisp shaded balls (16 px cells, 80% balls, shading 40).
- **dense_beads** — small cells (8 px) with 70% balls and stronger rim shading.
- **mosaic_domed** — 10 px cells, Medium coloring, 60% Brightness displacement and 100% balls.
- **rgb_scatter** — Crisp balls with 45% scatter, 30 degree scatter motion and 12 px cells.
- **twist_swirl** — 180 degree Radius twist around Y plus 35 degree array rotation.
- **spherize_dome** — 8 px cells displaced 80% into a Spherize Z-dome.
- **smooth_tilt** — Smooth coloring, 90 degree X-Axis twist and 25 degree XY rotation.
- **galaxy_whirl** — 60 degree Radius twist with 40 degree X15Z Axis rotation.

## Build
`Build.exe --dir plugins\cc_ball_action --check --json` then `Build.exe --dir plugins\cc_ball_action --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation.
