# Warp

NinoCut MainFX effect `com.themikudev.mainfx.warp` (After Effects 27.0.1 Distort, Warp, catalog `fx-native-warp`).

Warp deforms a layer with classic Illustrator/Photoshop-style warp shapes. Warp Style selects one of 13 documented shapes, Bend drives the primary warp amount, Horizontal Distortion and Vertical Distortion add keystone/trapezoid distortion, Wave Height / Wave Width / Wave Direction / Wave Phase control the Wave and Flag styles, and Corner pins the four layer corners. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut definition)

Adobe documents only that Warp's styles behave like Illustrator/Photoshop warps; it lists no individual controls, formulas, defaults or ranges. NinoCut implements each style as a closed-form inverse coordinate map (pixel centers at integer coordinates, y down) followed by shared post-distortions and bilinear source sampling. Let `cx = (W - 1) / 2`, `cy = (H - 1) / 2`, `hw = W / 2`, `hh = H / 2`, `ux = (x - cx) / hw` (clamped to [-1, 1] as `uc`), `vy = (y - cy) / hh` (clamped as `vc`), and `b = Bend / 100` in [-1, 1]. Each style produces a source sample coordinate `q = (qx, qy)` for output pixel `(x, y)`:

| Style | Inverse map q(x, y) | Effect |
| --- | --- | --- |
| **Bend** | If `abs(b) <= 0.0001`: identity. Else `R = W / (abs(b) * pi / 2)`, `Y = sign(b) * (y - cy)`, `d = hypot(x - cx, Y - R)`, `sy = ((x - cx)^2 + Y^2) / (d + R) - Y * 2R / (d + R)`, `th = atan2(x - cx, R - Y)`, `qx = cx + th * R`, `qy = cy + sign(b) * sy` | Cylindrical bend of the layer into an arc strip. Positive Bend arches the middle upward (edges drop); negative bends downward (smile). Stable rational form avoids cancellation for small Bend. |
| **Arc** | `qx = x`, `qy = y + b * (1 - uc^2) * hh * 0.25` | Parabolic bow: positive Bend lifts the vertical center, side edges stay pinned. |
| **Arch** | `f = b * 0.30 * (1 - uc^2)`, `qx = x`, `qy = (y + f * (cy + hh)) / (1 + f)` (identity if denominator <= 0.05) | Tapered arch pinned along the bottom edge: the lift grows linearly from 0 at the bottom to a maximum at the top center; positive Bend arches up, negative presses down. |
| **Bulge** | `qx = cx + (x - cx) * (1 - 0.5 * b * (1 - vc^2))`, `qy = cy + (y - cy) * (1 - 0.5 * b * (1 - uc^2))` | Separable barrel bulge: positive Bend magnifies the center in both axes (up to 2x at the center, corners unchanged); negative pinches. |
| **Shell Lower** | `den = max(0.05, 1 + 0.6 * b * ((cy + hh) - y) / H)`, `qx = cx + (x - cx) / den`, `qy = y` | Bottom edge anchored; upper content fans wider (positive Bend) or narrower (negative) horizontally toward the top. |
| **Shell Upper** | `den = max(0.05, 1 + 0.6 * b * (y - (cy - hh)) / H)`, `qx = cx + (x - cx) / den`, `qy = y` | Top edge anchored; lower content fans wider (positive Bend) or narrower horizontally toward the bottom. |
| **Wave** | `phi = radians(Wave Direction)`, `lam = max(2, W * Wave Width / 100)`, `A = H * Wave Height / 100 * 0.25`, `psi = radians(Wave Phase)`, `a = (x - cx) cos(phi) + (y - cy) sin(phi)`, `D = A * sin(2*pi*a/lam + psi)`, `qx = x - D * sin(phi)`, `qy = y - D * cos(phi)` | Parallel sine wave bands. Wave Direction rotates the wave analytically in the inverse map. |
| **Flag** | `lam = max(2, W * Wave Width / 100)`, `A = H * Wave Height / 100 * 0.5`, `psi = radians(Wave Phase)`, `x0 = cx - hw`, `tap = clamp((x - x0) / W, 0, 1)`, `D = A * tap * sin(2*pi*(x - x0)/lam + psi)`, `qx = x`, `qy = y - D` | Flag flutter along X: displacement is zero at the left edge and grows linearly to full amplitude at the right edge. Wave Direction is ignored. |
| **Fish** | `den = max(0.1, 1 + 0.5 * b * (1 - vc^2))`, `qx = (cx - hw) + (x - (cx - hw)) / den`, `qy = y` | Fish-body bulge: middle rows stretch horizontally (anchored at the left edge, up to 1.5x at 100% Bend), top and bottom rows stay put; negative values pinch the middle. |
| **Rise** | `s = clamp(1 + 0.35 * b * vc, 0.12, 4)`, `qx = cx + (x - cx) / s`, `qy = cy + (y - cy) / s` | Perspective rise: positive Bend makes the top recede (shrinks and compresses toward the top) while the bottom grows; negative reverses. |
| **Fish Eye** | If `r = hypot(ux, vy) < 1`: `k = 1 / (1 + 0.9 * b * (1 - r)^2)`, `qx = cx + (x - cx) * k`, `qy = cy + (y - cy) * k`; else identity | Radial fisheye inside the inscribed ellipse: positive Bend magnifies the center with a steep radial falloff, negative pinches; outside r >= 1 unchanged. |
| **Inflate** | If `r = hypot(ux, vy) < 1`: `k = 1 - 0.55 * b * (1 - r^2)`, `qx = cx + (x - cx) * k`, `qy = cy + (y - cy) * k`; else identity | Spherical inflation of the central ellipse: positive Bend magnifies the middle (spherical falloff), negative shrinks it; outside r >= 1 unchanged. |
| **Twist** | If `r = hypot(ux, vy) < 1`: `e = 1 - r`, `a = b * 1.5 * pi * e^2`, `qx = cx + (x - cx) cos(a) + (y - cy) sin(a)`, `qy = cy - (x - cx) sin(a) + (y - cy) cos(a)`; else identity | Radius-dependent rotation: at Bend 100 the center turns by 270 degrees (b = 1 -> a = 1.5*pi), falling smoothly to zero at r = 1. |

**Shared post-distortion (applied to q after the style, before Corner pinning):**

- `hd = Horizontal Distortion / 100`, `vd = Vertical Distortion / 100`: `qy' = cy + (qy - cy) * (1 + 0.5 * hd * clamp((qx - cx) / hw, -2, 2))`, `qx' = cx + (qx - cx) * (1 + 0.5 * vd * clamp((qy - cy) / hh, -2, 2))` (both read the pre-distortion q).
- **Corner:** with `c = Corner / 100`, `ex = min(x, W - 1 - x) / max(W - 1, 1)`, `ey = min(y, H - 1 - y) / max(H - 1, 1)`, corner mask `m = (1 - smoothstep(0, 0.25, ex)) * (1 - smoothstep(0, 0.25, ey))`, blend `q = mix(q, (x, y), c * m)`. This pins the exact four corners and fades the pin smoothly to zero 25% of the layer width/height in from each edge, for every style.
- **Sampling:** bilinear source lookup with clamped edges when q lies inside `[0, W-1] x [0, H-1]` (0.0005 px tolerance); outside the layer the output is transparent `(0, 0, 0, 0)`. Premultiplied RGB and alpha are warped together. Bend, Arc and Arch all use positive Bend = upward/arch; all styles are the identity at Bend 0 with zero distortions, Corner 0 and (for Wave/Flag) zero Wave Height or Phase 0.

## Defaults and NinoCut choices

Adobe does not publish numeric defaults or ranges for Warp. NinoCut defaults: Warp Style Bend, Bend 25%, Horizontal Distortion 0%, Vertical Distortion 0%, Wave Height 20%, Wave Width 25%, Wave Direction 0 degrees, Wave Phase 0 degrees, Corner 0%. Ranges: Bend and distortions -100..100, Wave Height 0..100, Wave Width 1..200, Wave Direction and Wave Phase -360..360, Corner 0..100.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| warp_style | enum | "Bend" | Bend, Arc, Arch, Bulge, Shell Lower, Shell Upper, Wave, Flag, Fish, Rise, Fish Eye, Inflate, Twist | Warp shape: Bend (cylindrical arc strip), Arc (parabolic bow), Arch (bottom-pinned tapered arch), Bulge (separable barrel), Shell Lower / Shell Upper (fan from the bottom / top edge), Wave (rotatable sine bands), Flag (tapered sine flutter from the left edge), Fish (middle-row horizontal bulge anchored left), Rise (perspective recession), Fish Eye (radial fisheye), Inflate (spherical inflation), Twist (radius-dependent rotation). |
| bend | float | 25 | -100..100 (percent) | Primary warp amount. 0 is always the identity; sign direction depends on the style as documented in the README (for Bend, Arc and Arch positive bends the middle upward; negative bends downward). Wave Height/Width/Phase rather than Bend drive Wave and Flag. |
| horizontal_distortion | float | 0 | -100..100 (percent) | Keystone/trapezoid distortion: scales source Y offsets proportionally to horizontal position (positive widens/enlarges the right side vertically, negative the left side). Applied after the style warp. |
| vertical_distortion | float | 0 | -100..100 (percent) | Keystone/trapezoid distortion: scales source X offsets proportionally to vertical position (positive widens/enlarges the bottom side horizontally, negative the top side). Applied after the style warp. |
| wave_height | float | 20 | 0..100 (percent) | Wave amplitude for the Wave and Flag styles, in percent of layer height. Wave uses amplitude = Wave Height / 100 * H * 0.25; Flag tapers it from the left edge to the right with amplitude = Wave Height / 100 * H * 0.5. |
| wave_width | float | 25 | 1..200 (percent) | Wavelength for the Wave and Flag styles, in percent of layer width (wavelength = max(2 px, Wave Width / 100 * W)). Smaller values pack more ripples across the layer. |
| wave_direction | float | 0 | -360..360 (degrees) | Wave propagation direction in degrees for the Wave style (0 = along +X with vertical displacement; 90 = along +Y with horizontal displacement). Rotation is resolved analytically in the inverse mapping. Ignored by Flag, which always flutters along X. |
| wave_phase | float | 0 | -360..360 (degrees) | Phase offset of the sine wave in degrees for Wave and Flag. Animate linearly to make the waves travel. |
| corner | float | 0 | 0..100 (percent) | Corner pin strength. 0 = off; higher values blend the warped sample coordinate back toward the original pixel near the four layer corners (full pin at the exact corner, fading smoothly to zero 25% of the layer width/height in from each edge), keeping corners fixed for every style. |

## Limits and edge cases

- Closed form, no loops: each pixel evaluates one style branch and one bilinear source sample (four channel lookups).
- Every style stays inside the fixed output frame; warped content leaving the source bounds becomes transparent rather than being wrapped.
- Strong negative Bend values on Arch/Fish/Rise/Shell styles approach their guards (Arch denominator > 0.05, Fish denominator >= 0.1, Rise factor 0.12..4, Shell denominator >= 0.05) and saturate smoothly instead of dividing by zero.
- Twist/Fish Eye/Inflate affect only the central ellipse (normalized radius < 1); corners of the bounding box remain unwarped.
- No anti-aliasing beyond bilinear sampling; hard fold edges and extreme zoom can alias.

## Presets

- **bend_arch**: Classic cylindrical Bend, 45%: layer bent into an upward arc strip.
- **arc_up**: Parabolic Arc upward: center lifts while the side edges stay pinned.
- **arch**: Bottom-pinned Arch: top edge lifts most at the center.
- **bulge**: Separable barrel Bulge magnifying the center in both axes.
- **shell_upper**: Shell Upper: top edge anchored, content fans wider toward the bottom.
- **shell_lower**: Shell Lower: bottom edge anchored, content fans wider toward the top.
- **wave**: Horizontal sine Wave bands with 30% height, 30% width and 60 degree phase.
- **flag**: Flag flutter along X, pinned at the left edge and swinging widest at the right.
- **fish**: Fish body bulge: middle rows stretch horizontally, top and bottom rows stay put.
- **rise**: Perspective Rise: top recedes and narrows, bottom grows.
- **fish_eye**: Radial Fish Eye lens magnifying the center.
- **inflate**: Spherical Inflate bulging the central disk.
- **twist**: Twist: center rotates up to 270 degrees at Bend 60, falling off to zero at the inscribed circle.
- **keystone_pinned**: Bend combined with Horizontal/Vertical Distortion keystone and Corner pinning at 60%.
