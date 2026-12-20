# Fractal Background

NinoCut MainFX effect `com.themikudev.mainfx.universe_fractal_background` — a clean-room remake of Maxon/Red Giant **Universe — Fractal Background** (catalog `fx-rg-universe-fractal-background`, category Generators), implemented only from public documentation notes in `research/parts/redgiant_u02.md`. No Red Giant source code, binaries or presets were used.

## Behavior

A seamless looping procedural fractal background generator. It builds a noise field from six clean-room fractal types, refines it (contrast, brightness, invert, directional blur), maps it through a three-color gradient, applies an optional Text Area stage, and composites the resulting layer over the original footage.

### Clean-room model

1. **Looping noise lookup** — pixel coordinates are centered and height-normalized, rotated by `Angle + Rotations` (the field spins opposite to the dial), scaled by `Aspect` and `Scale/100`, shifted by `Scroll X/Y / 100`, and moved along a closed circle of radius 0.55 with `phase = 2π * frame * AnimationSpeed / max(LoopDuration, 1)`. Because the lookup path is a closed circle, frame = LoopDuration / AnimationSpeed matches frame 0.
2. **Fractal types** — `Perlin` (fbm2), `Billowed` (1 - |2n-1|), `Ridged` (sharpened (1 - |2n-1|)^2), `Cellular` (Worley F1 distance mixed with fbm), `Warp` (domain-warped fbm), `IQ` (trig plasma modulated by low-octave fbm). `Complexity` clamps to 1..8 octaves (SDK fbm2 limit; docs examples 1, 5, 10).
3. **Appearance** — optional Invert, then `(n - 0.5) * Contrast + 0.5` (clamped; docs examples 0.8 and max 8.0), then brightness `n * (1 + 0.5 * Brightness/100)` so highlights lift most.
4. **Directional blur** — a 5-tap cross average over the noise field: 3-tap box along x at `Blur Horizontal` and along y at `Blur Vertical`, radii in 1080p-scaled pixels.
5. **Three-color map** — `Color Dark` at 0, `Color Mid` at 0.5, `Color Light` at 1, linearly interpolated.
6. **Text Area** — off when `Text Area Preset` is None. Otherwise the text-area shape is centered at `(Point A + Point B)/2 + offsets`, half-width `|A.x - B.x|/2`, half-height `Height/200` (Lower Third clamps it to 0.17 and shifts the center down by 0.28). Metric is `max(|dx|, |dy|)` (rectangular) or `hypot(dx, dy)` (elliptical); mask is `1 - smoothstep(1, 1 + featherWidth, metric)`.
   - Hard Backdrop: forced rectangle, sharp edge, outside of the bar veiled by Color at Opacity.
   - Soft Fuzz: forced ellipse, wide feather, outside veiled by Color at 0.6 * Opacity.
   - Lower Third: rectangle band in the lower third, medium feather, outside veiled at Opacity.
   Inside the mask the pure fractal gradient shows. `Mask Invert` swaps inside/outside. `Cutout` makes the layer exist only inside the mask (alpha = mask), revealing the original footage elsewhere.
7. **Composite** — the layer is composited over the source with standard premultiplied blend+source-over using Blend Mode (Normal, Multiply, Screen, Overlay, Soft Light, Add, Darken, Lighten). `Blend with Original` then mixes between the composite and the untouched source (100 = original image only, 0 = background layer only).

Output is premultiplied RGBA8 at source dimensions; opaque unless Cutout reveals transparent/source areas.

## Parameters

32 parameters across Fractal Noise / Color Map / Blend / Text Area: `loop_duration`, `scale`, `angle`, `brightness`, `contrast`, `aspect`, `scroll_x`, `scroll_y`, `rotations`, `animation_speed`, `fractal_type`, `complexity`, `invert`, `blur_horizontal`, `blur_vertical`, `color_dark`, `color_mid`, `color_light`, `blend_mode`, `blend_with_original`, `text_area_preset`, `height`, `feather`, `opacity`, `color`, `vertical_offset`, `horizontal_offset`, `shape`, `mask_invert`, `cutout`, `point_a`, `point_b`. See `marketplace.json` for types, defaults, ranges, labels and descriptions.

## Presets

`default`, `neon_dusk`, `solar_ridges`, `cellular_lagoon`, `warp_aurora`, `iq_plasma`, `hard_backdrop_title`, `soft_fuzz_lower_third`, `lower_third_cutout`, `footage_overlay`.

## Clean-room approximations and limitations

- Public documentation lists controls and examples (Scale 20/100/500, Contrast 0.8..8.0, Aspect 0.2/1/10, Blur Vertical example 5, Complexity 1/5/10) but not the noise math, palette defaults, blend-mode list, feather/offset units or default preset values. All formulas, defaults, ranges, palette colors and the 10 presets are clean-room choices.
- "None" is added as a Text Area Preset option so the stage can be disabled; the official three presets are Hard Backdrop, Soft Fuzz and Lower Third.
- The seamless loop uses 2D fbm on a closed circular lookup path rather than an undocumented higher-dimensional evolution; Complexity above 8 clamps to 8 octaves.
- Text-area presets force their documented shape (Hard Backdrop/Lower Third rectangular, Soft Fuzz elliptical), so the Shape control only applies to the default feather behavior. The veil model (Color applied outside the shape at Opacity, pattern kept clear inside) is an approximation of the documented text-area look.
- Blur Horizontal/Vertical are 3-tap box blurs along the transformed noise field (not spatial image blurs).
- Blend with Original 100% returns the original pixels exactly; Cutout reveals the original layer through transparent regions.

## Build

Built with NinoCut Plugin SDK 1.8.0: `Build.exe --dir plugins/universe_fractal_background --check --json` and `Build.exe --dir plugins/universe_fractal_background --out <path>/plugin.wasm --no-package --json`.
