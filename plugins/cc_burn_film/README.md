# CC Burn Film

NinoCut MainFX effect `com.themikudev.mainfx.cc_burn_film` (After Effects 27.0.1 Stylize, Cycore CC Burn Film, catalog `fx-native-cc-burn-film`).

CC Burn Film creates the illusion of film burning or melting in a projector. **Burn** controls how far the burn has progressed, **Center** is the position where burning first appears, and **Random Seed** generates the burn pattern. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut approximation)

Let `W, H` be the frame size, `C = (Center.x * W, Center.y * H)`, `D = max(0.5 * hypot(W, H), 1)`, and normalized offsets `ox = (x - Cx) / D`, `oy = (y - Cy) / D`, distance `d = hypot(ox, oy)` (0 at Center, ~1 at the frame corners).

- Seeded noise: `n1 = fbm2(ox*2.6 + 3.1, oy*2.6 + 7.7, seed*1.37 + 11, 2)`, `n2 = noise2(ox*7 + 19.3, oy*7 + 4.1, seed*0.71 + 5)`.
- Shaped distance: `val = d + 0.42*(n1 - 0.5) + 0.14*(n2 - 0.5)`.
- Burn front: `front = b * (Radius * 2 + 0.4)` with `b = clamp(Burn, 0, 100) / 100`. At Burn 100 the front is at least 1.4 while `val <= 1.28`, so the whole frame is consumed; at Burn 0 the effect is gated off.
- Burn mask: `burnt = (1 - smoothstep(front - 0.12, front, val)) * gate`; ember ring: `ring = smoothstep(front - 0.12, front, val) * (1 - smoothstep(front, front + Glow Width, val)) * gate`, where `gate = Burn > 0`.
- Heat warp: `qx = x + 5 * ring * (noise2(ox*9 + 31, oy*9 + 13, s2 + 17) - 0.5)`, same for `qy`; the source is sampled bilinearly at `(qx, qy)` with clamped edges.
- Color: charred color `burn_color * (0.7 + 0.6*n2)` replaces the warped source by `burnt`; ember color `ember_color * Glow Intensity * ring` is added; both are premultiplied by the sampled alpha `a` and clamped to `[0, a]`.
- Final: `out = mix(source, effect, Blend / 100)` componentwise on premultiplied RGBA.

## Defaults and NinoCut choices

Adobe does not document numeric defaults for Burn, Center or Random Seed, nor the burn algorithm. NinoCut defaults: **Burn 0%**, **Center [0.5, 0.5]**, **Random Seed 0**. Approximation extensions and defaults: **Radius 0.8** (range 0.5..2.0), **Burn Color #1a0904**, **Ember Color #ff8420**, **Glow Width 0.12** (0.02..0.6), **Glow Intensity 1.0** (0..3), **Blend with Original 100%** (0..100). The effect is fully deterministic for a given seed; no ambient clock or randomness is used.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| burn | float | 0 | 0..100 (percent) | Amount of burning; 0 = untouched source, 100 = fully consumed. Animate (keyframe) to make the film burn away from Center. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized position (0..1 across the frame) where the burning first appears; default [0.5, 0.5] is frame center. |
| random_seed | float | 0 | 0..9999 | Random seed from which the burn pattern (noise mask and ember warp) is generated; change it for a different burn shape. |
| radius | float | 0.8 | 0.5..2 | Normalized burn front reach. Larger values make the burn cover more of the frame at a given Burn amount; at Burn 100 the whole frame is always consumed. |
| burn_color | color | "#1a0904" | color | Charred (burnt film) color replacing the source inside the burn mask. |
| ember_color | color | "#ff8420" | color | Glowing ember color added along the burning front. |
| glow_width | float | 0.12 | 0.02..0.6 | Width of the glowing ember ring outside the burn front, in normalized half-diagonal units. |
| glow_intensity | float | 1 | 0..3 | Additive strength of the ember glow ring. |
| blend | float | 100 | 0..100 (percent) | 0 = untouched original source, 100 = full burn effect, intermediate values mix between them. |

## Inputs

None (uses `source` only).

## Presets

- **subtle_burn**: Light 15% burn starting at the center.
- **ember**: 30% burn with a strong wide ember ring.
- **half_burnt**: 50% burn with default radius and seed 3.
- **heavy_burn**: 80% burn with a wider reach (radius 1.0), seed 7.
- **full_burn**: Burn 100: the entire frame is consumed.
- **off_center**: Burn 45 starting in the upper-left quadrant at [0.28, 0.34].
- **cool_seed**: Seed 42 burn 60 with reduced glow and 85% blend over the source.

## Limits and edge cases

- The AE burn/melt algorithm is undocumented; this is a closed-form fbm/noise burning-front approximation, not a bit-exact Cycore match. Dark charred patches, an additive ember ring and a small refractive warp near the front convey the burn/melt look in one pass.
- Alpha is preserved from the warped source; RGB stays premultiplied and is clamped to the sampled alpha, so transparent source areas stay transparent.
- Cost per pixel: one 2-octave `fbm2`, five `noise2` calls and one bilinear source lookup (closed form, no loops, no passes).
- Burn is animatable (keyframe 0..100 to burn the frame away from Center). At Burn 0 the output equals the untouched source regardless of the other parameters.
