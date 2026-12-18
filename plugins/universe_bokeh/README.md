# Bokeh

NinoCut MainFX effect `com.themikudev.mainfx.universe_bokeh` (Universe by Maxon / Red Giant | Blurs and Glows | Bokeh, catalog `fx-rg-universe-bokeh`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Clean-room NinoCut DSL v3 remake written only from the public research notes (`redgiant_u01.md`); no third-party source code was used. Universe Bokeh produces realistic lens-blur looks from almost any footage with eight highlight shapes, Blur Amount, Blur Angle, Highlight Boost, Bokeh Ratio squeeze and an optional Camera Focus group (custom grayscale blur map, Focal Length, Invert Blur Map, and a focus field with Focus Position, Size, Attenuation and Aspect Ratio). The notes document the controls and their qualitative effects but not algorithms, numeric ranges or most defaults; every formula, default, range and cap below is an explicit clean-room choice.

## Optional input

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| blur_map | map | no | Grayscale custom blur map for Camera Focus, supplied with `--effect-input blur_map=<image>`. Sampled 1:1 at layer pixel coordinates with bilinear filtering and clamped edges (no resize; pre-size the map to the layer). Map value `M = clamp(0.2126 R + 0.7152 G + 0.0722 B, 0, 1)` of the stored (premultiplied) RGB. Read only when `camera_focus` and `use_blur_map` are on. Omitted input reads as black (M = 0). |

## Formula (explicit NinoCut definition)

All inputs are premultiplied RGBA8. Parameters are clamped to their declared ranges.

**1. Local bokeh radius.** Base radius `R = clamp(Blur Amount, 0, 1000) * 0.1` pixels (0..100 px).

- With `camera_focus` off: `R_local = R` (all highlights the same size).
- With `camera_focus` on: `R_local = R * map_factor * field_factor`.
  - **Blur map** (only when `use_blur_map` is on; otherwise `map_factor = 1`): sample the map at the pixel to get `M`; if `invert_blur_map` then `M = 1 - M`. Let `f = Focal Length / 100` and pivot `p = f`; then `map_factor = clamp(|M - p| / max(max(p, 1 - p), 0.001), 0, 1)`. At `f = 0` white map areas blur most and dark foreground stays sharp; at `f = 1` dark areas blur most and white distant areas stay sharp; at `f = 0.5` the mid-gray plane is sharp. An absent map reads as M = 0.
  - **Focus field**: center `(cx, cy) = (focus_position.x * (width - 1), focus_position.y * (height - 1))`. Characteristic half-size `S = focus_size / 100 * 0.5 * hypot(width, height) * (0.5 + 0.5 * f)` px (so Focal Length also widens the field). With `a = focus_aspect / 100` in [-1, 1]: `g = 3.3 * ((a + 0.65) / 1.65)^2.2` for `a >= -0.65`, else `g = -3.3 * ((-0.65 - a) / 0.35)^2.2`; axis ratio `2^g` gives a circle at `a = -0.65`, a 1.34:1 wide oval at `a = 0`, a 9.85:1 horizontal band at `a = +1` and a 1:9.85 vertical band at `a = -1` (band boundaries approach straight horizontal/vertical edges). Half-extents `wx = S * 2^(g/2)` and `wy = S * 2^(-g/2)`. Superellipse exponent `q = 2 - 0.3 * max(0, 1 - (|a| / 0.65)^2)` (1.7 at 0 = slightly pointed almond oval, 2.0 for |a| >= 0.65). Normalized distance `d = (|(x - cx) / wx|^q + |(y - cy) / wy|^q)^(1/q)`. With `w = Attenuation / 100`: `field_factor = smoothstep(1 - w, 1 + w, d)` when `w > 0` (0 inside `d <= 1 - w`, 1 outside `d >= 1 + w`, 0.5 on the field boundary), and `field_factor = step(1, d)` for `w = 0` (hard edge). If `S <= 0.0001` (Size 0) the field is empty and `field_factor = 1` everywhere.
- If `R_local < 0.001` the source pixel is copied unchanged (identity). This covers Blur Amount 0, full in-focus field pixels (sharp field) and zero map factor.

**2. Shape boundary radius.** For tap angle `t` in the shape frame (radians):

- **Circle**: `r_b(t) = 1`.
- **Polygons** (`n = 3` Triangle, 4 Square, 5 Pentagon, 6 Hexagon, 7 Heptagon, 8 Octogon; "Octogon" is spelled as in the documented shape list): `r_b(t) = cos(pi/n) / cos(mod(t, 2*pi/n) - pi/n)`. Vertices (radius 1) lie on the +x axis at multiples of `2*pi/n`, edge midpoints at radius `cos(pi/n)`.
- **Star** (5-point): `u = mod(t, 2*pi/5)`, half-sector `h = pi/5`, outer radius 1 at `u = 0`, inner radius 0.45 at `u = h`: `r_b = 1 - 0.55 * u / h` for `u <= h`, else `r_b = 0.45 + 0.55 * (u - h) / h`.

**3. Bokeh Ratio squeeze and Blur Angle rotation.** `s = clamp((Bokeh Ratio - 50) / 50, -1, 1)`; axis scales `sx = 2^(0.8 * s)` and `sy = 2^(-0.8 * s)` (area-preserving: 50 -> (1, 1), 0 -> (0.574, 1.741) tall, 100 -> (1.741, 0.574) wide). Shape-frame tap offset `(lx, ly) = (rho * r_b(t) * cos(t) * sx, rho * r_b(t) * sin(t) * sy)`. With `A = radians(mod(Blur Angle, 360))` (positive = clockwise on screen, y down): `dx = (lx * cos(A) - ly * sin(A)) * R_local`, `dy = (lx * sin(A) + ly * cos(A)) * R_local`. Each tap samples the source at `(x + dx, y + dy)` with bilinear filtering and clamped edges (wrap 0).

**4. 19-tap disc.** Tap `k = 0` is the center (`rho = 0`); `k = 1..6` form the inner ring at `rho = 0.5` and angles `60*(k - 1) + 30` degrees; `k = 7..18` form the outer ring at `rho = 1` and angles `30*(k - 7)` degrees (0, 30, ..., 330). Every tap has base weight `1/19`.

**5. Highlight Boost.** For a tap `(Tr, Tg, Tb, Ta)`, straight color `S = clamp(T / Ta, 0, 1)` (0 when `Ta <= 1e-5`), luminance `L = 0.2126 Sr + 0.7152 Sg + 0.0722 Sb`, highlight mask `m = smoothstep(0.35, 0.95, L)`, and `b = clamp(Highlight Boost, -100, 100) / 100`. Gain `G = 1 + 2.5 * b * m` for `b >= 0` (default +60: up to 2.5x; +100: up to 3.5x, sparkly) and `G = 1 + 0.9 * b * m` for `b < 0` (-100: bright taps down to 0.1x, a general flat blur). Accumulate `acc_rgb += (1/19) * G * T_rgb`, `acc_a += (1/19) * Ta` and `gain_sum += (1/19) * G`.

**6. Output.** `A_out = clamp(acc_a, 0, 1)` and `RGB_out = clamp(acc_rgb / max(gain_sum, 1e-6), 0, A_out)`. Dividing by `gain_sum` makes Highlight Boost a relative tap weighting: uniform frames are never brightened and pass through unchanged at any Highlight Boost, while bright taps dominate mixed surroundings. RGB is clamped to the output alpha to preserve premultiplied alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shape | enum | "Circle" | Triangle, Square, Circle, Pentagon, Hexagon, Heptagon, Octogon, Star | Highlight shape of the bokeh disc. Polygons have n sides with circumradius 1; Star is a 5-point star with outer radius 1 and inner radius 0.45. ("Octogon" is spelled as in the documented Universe shape list.) |
| blur_amount | float | 100 | 0..1000 (px) | Bokeh strength; local base radius R = Blur Amount * 0.1 pixels (0..100 px radius). 0 or any zero local radius is identity. Documented examples use 100, 150, 240, 500 and 600. |
| blur_angle | float | 0 | 0..360 (degrees) | Rotates the shaped bokeh footprint (and its Bokeh Ratio squeeze axis) around each pixel; 0 = upright, positive = clockwise on screen. |
| highlight_boost | float | 60 | -100..100 (%) | Relative luminance weighting of bright taps: -100 gives a general flat blur (bright taps down to 0.1x weight), 0 is neutral, +60 (default) boosts bright taps up to 2.5x, +100 gives sparkly bokeh up to 3.5x. Normalized so uniform areas never brighten. |
| bokeh_ratio | float | 50 | 0..100 (%) | Squeezes the bokeh shape: 50 = no distortion, lower values stretch vertically (0 = tall 0.57 x 1.74), higher values stretch horizontally (100 = wide 1.74 x 0.57). Area-preserving axis scales 2^(+/-0.8*q). |
| camera_focus | bool | false | bool | Enables the Camera Focus group. Off: all bokeh highlights use the same radius. On: local radius = R * blur-map factor * focus-field factor. |
| use_blur_map | bool | false | bool | Clean-room switch that enables the optional blur_map input (NinoCut cannot detect whether an input was supplied; off = focus field only). On: map value M is the Rec.709 luma of the stored blur_map RGB; an absent map reads as black (M = 0). |
| focal_length | float | 50 | 0..100 (%) | Sets the blur-map focal pivot p = Focal Length/100: 0 keeps dark/near map areas sharp and blurs white/background areas most; 100 keeps white/distant areas sharp and blurs dark/near areas. Also scales the focus-field half-size by 0.5 + 0.5*p (both map and field are affected at once). |
| invert_blur_map | bool | false | bool | Inverts the sampled custom blur map value (M -> 1 - M) before the focal-pivot calculation; affects the map factor only (active with camera_focus and use_blur_map). |
| focus_position | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the focus field in normalized layer coordinates (0..1, 0.5/0.5 = frame center). |
| focus_size | float | 35 | 0..100 (%) | Dimensional size of the focus field: characteristic half-size S = Size/100 * 0.5 * hypot(width, height) * (0.5 + 0.5*focal_length/100) pixels. 0 = no sharp field (full blur everywhere outside the blur-map factor). |
| attenuation | float | 37 | 0..100 (%) | Grades the transition between the sharp focus field and the blurred out-of-focus area: field factor = smoothstep(1 - w, 1 + w, d) with w = Attenuation/100 and field metric d (d <= 1 - w sharp, d >= 1 + w fully blurred). 0 = hard field edge. |
| focus_aspect | float | 0 | -100..100 (%) | Orientates and shapes the focus field: 0 = roughly almond-shaped wide oval, -65 = circle, positive values orient horizontally, negative vertically; +/-100 approach straight-edged horizontal/vertical bands. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_circle` | Canonical circular bokeh at the default look: Blur Amount 100, Circle, Highlight Boost 60, Bokeh Ratio 50. |
| `hex_bokeh` | Rotated hexagonal highlight bokeh (Blur Amount 240, Hexagon, Blur Angle 15, Highlight Boost 80). |
| `star_sparkle` | Sparkly 5-point star bokeh at maximum Highlight Boost 100. |
| `anamorphic_wide` | Wide anamorphic squeeze (Bokeh Ratio 95, documented horizontal-stretch look) with Blur Amount 300. |
| `tall_squeeze` | Tall vertical squeeze (Bokeh Ratio 15) on an octagonal bokeh, Blur Amount 260. |
| `flat_blur` | General flat lens blur with Highlight Boost -100 (no sparkle emphasis). |
| `focus_field` | Camera Focus oval field: sharp center, blurred outside (Size 30, Attenuation 37, Aspect Ratio 0). |
| `focus_band` | Camera Focus horizontal band (Aspect Ratio 80, Focus Position center, Size 45, Attenuation 50) with rotated octagonal bokeh. |

## Defaults, ranges and NinoCut choices

- **Documented by the research notes**: Shape options Triangle, Square, Circle, Pentagon, Hexagon, Heptagon, Octogon, Star; Blur Amount with examples 100, 150, 240, 500 and 600 (default/range not documented); Blur Angle default 0; Highlight Boost default 60, range -100..100 (-100 = general flat blur, 100 = almost surreal sparkly texture); Bokeh Ratio default 50, range 0..100 (lower = vertical stretching, higher = horizontal stretching, no distortion at 50); Camera Focus Enable checkbox; Custom Blur Map (grayscale, whiter areas receive more blur, darker less); Focal Length 0..100% (0 keeps foreground clear and blurs background, higher values blur the foreground while bringing distant objects into focus); Invert Blur Map; Focus Position; Size; Attenuation (example 37%); Aspect Ratio (positive = horizontal, negative = vertical, -65% = circle, 0% = roughly almond-shaped oval, -100% and 100% = nearly straight focal-field edges).
- **Clean-room defaults**: `shape` Circle, `blur_amount` 100, `blur_angle` 0, `highlight_boost` 60, `bokeh_ratio` 50, `camera_focus` off, `use_blur_map` off, `focal_length` 50, `invert_blur_map` off, `focus_position` [0.5, 0.5], `focus_size` 35, `attenuation` 37, `focus_aspect` 0.
- **Clean-room ranges/caps**: `blur_amount` 0..1000 px (R = 0.1 * amount, so at most 100 px radius); `blur_angle` 0..360 degrees; `highlight_boost` -100..100; `bokeh_ratio` 0..100; `focal_length` 0..100; `focus_size` 0..100; `attenuation` 0..100; `focus_aspect` -100..100. Blur Amount's unit, range and radius conversion, the squeeze exponent 0.8, the 19-tap layout, the shape formulas, the star inner radius 0.45, the highlight gain curve and threshold, the superellipse focus-field geometry, the focal-pivot map model and the focal-length field scaling are explicit NinoCut definitions, not Maxon/Red Giant algorithms. `use_blur_map` is an added clean-room switch because NinoCut cannot detect whether an optional input was supplied (the same approach as Camera Lens Blur's map channel); with it on, an absent map reads as black.

## Limits and approximations

- **Fuel**: a single shader pass with a fixed 19-iteration loop (19 RGBA taps = 76 bilinear channel fetches per pixel, plus 3 fetches when the optional blur map is read; 4 nearest reads on the identity path). Cost is constant per pixel and independent of Blur Amount, Bokeh Ratio and Camera Focus, within the ~17-21 tap guidance. All 8 presets and the default render pass at 64x64 (4096 px) inside the NinoCut 1.5.1 host budget of 200M fuel per process_v2 call. NinoCut 1.5.1 applies that budget per call and consumption scales with pixel count, so frames larger than 64x64 (80x80 and above were measured) can exhaust fuel; this is the same documented host limitation seen with the existing 18-tap Camera Lens Blur plugin, and v1.5.1 has no fuel override.
- **Sparse disc quadrature**: 19 taps approximate the bokeh disc. Isolated small highlights can show a discrete multi-tap cluster or ring pattern instead of a perfectly continuous filled bokeh shape; large highlights, smooth gradients and backgrounds blur naturally. Sampling is deterministic with no per-frame jitter, noise or quality levels.
- **Highlight Boost** is a normalized relative weighting on straight 0..1 encoded luminance of RGBA8 taps (no HDR/overbright values exist in RGBA8); transparent taps (alpha <= 1e-5) read as black and are never boosted. Because weights are normalized, uniform frames are unchanged at any Highlight Boost setting.
- **Edges** always clamp (replicate) in bilinear source and map fetches (wrap 0); there is no repeat/mirror mode, so border energy is preserved.
- **Blur map**: NinoCut cannot read extra-input dimensions or detect a missing optional input; the map is sampled 1:1 at layer pixel coordinates with clamped edges and an omitted/black map has M = 0. Pre-size the map to the layer. The focal-pivot mapping (|M - p|) is a clean-room emulation of depth-of-field, not a physical camera or depth model.
- **Camera Focus field**: the focus field is a 2D superellipse in screen space, not a depth-aware region. Aspect Ratio reproduces the documented qualitative progression (almond oval at 0, circle at -65, horizontal/vertical orientation, nearly straight band edges at +/-100) with a smooth piecewise log-ratio curve. Focus Position uses normalized layer coordinates; all focus parameters can be keyframed. Size 0 makes the field empty (full blur outside the map factor); Attenuation 0 gives a hard field edge.
- **Alpha**: premultiplied RGBA in and out; alpha is a plain (1/19) weighted average of tap alphas while RGB uses the highlight-gain weights and is clamped to the output alpha. Fully transparent inputs produce fully transparent black.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_bokeh' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_bokeh' --json
```

License MIT. Original NinoCut DSL v3 implementation.
