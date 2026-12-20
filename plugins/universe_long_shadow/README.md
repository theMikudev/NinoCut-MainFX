# Long Shadow

NinoCut MainFX effect `com.themikudev.mainfx.universe_long_shadow` — clean-room remake of Maxon / Red Giant **Universe — Long Shadow** (Universe | Stylize, catalog `fx-rg-universe-long-shadow`). Output: source-sized premultiplied `rgba8`.

Written only from the public research notes (`research/parts/redgiant_u05.md`); no Red Giant code, binaries or presets were used. The notes describe the long-shadow controls and 15-preset bundle count, but no algorithm, numeric defaults/ranges or preset names; every formula, default, range, cap and preset look below is an explicit clean-room choice.

## Behavior

The shadow is generated from the source **alpha matte** (premultiplied RGBA8), so it is intended for keyed text/logos/elements with transparency; an opaque full-frame source hides the shadow behind itself when Composite Over Source is on.

1. **Matte prep / Source Crop / Expansion (pass 1).** Alpha is sampled with bilinear filtering; when Enable Source Crop is on, only pixels whose normalized x lies in `[crop_left, crop_right]` may cast a shadow. When Expansion > 0.25 px, alpha is dilated with a 5-tap cross (center plus ±Expansion in x and y), growing the silhouette outward.
2. **Doubling propagation (passes 2–7).** At every pixel, each pass takes `max(prev(p), prev(p − d*s))` with offsets 1, 1, 2, 4, 8, 16 px along the shadow direction `d = (cos(angle), sin(angle))` (y down). This yields the maximum matte alpha over the ray segment of reach 1, 2, 4, 8, 16 and 32 px behind each pixel, with no gaps.
3. **Length extrapolation (final shader).** Reach is assembled from overlapping chunks along the ray:
   - Length < 1 px: one 1 px chunk ending at Length (at most 1 px overlap at the source).
   - 1..8 px: 1 px chunks from the reach-1 pass (pass 2).
   - 8..32 px: 8 px chunks from the reach-8 pass (pass 5).
   - 32..480 px: 32 px chunks from the reach-32 pass (pass 7); full chunks cover `[0, floor(L/32)*32]`, and when Length is not a multiple of 32 one extra overlapping chunk is placed at `Length − 32`, so the shadow ends at exactly Length. Maximum Length is capped at **480 px**.
   - The shadow alpha is the maximum matte alpha along the ray `[0, Length]` (hard extrusion, no distance fade).
4. **Mask (optional).** Center `mask_position * (W,H)`; rotate pixel offset by `mask_angle`. Half extents are `W * mask_width/200` and `H * mask_height/200` (so 100% = half-frame compatible, 60% default ≈ 60% of frame size). Normalized distance `d` is `max(|lx|/hw, |ly|/hh)` for Rectangle or `hypot(lx/hw, ly/hh)` for Ellipse. With feather `f = mask_feather/100`: `mask = 1 − smoothstep(1 − f, 1, d)`; for f = 0, `mask = (d <= 1 ? 1 : 0)`. Invert flips the mask. **Show Mask** outputs the mask as opaque grayscale.
5. **Color and opacity.** `shadow_alpha = clamp(shadow * mask * shadow_opacity/100, 0, 1)`, tinted by Color.
6. **Composite.** Composite Over Source on: source-over-shadow, `rgb = src_rgb + color * shadow_alpha * (1 − src_a)`, `a = src_a + shadow_alpha * (1 − src_a)` (premultiplied). Off: output only the shadow layer `rgb = color * shadow_alpha`, `a = shadow_alpha`.

## Parameters

18 parameters across Modifying the Effect, Source Crop, Mask and Output groups: `angle` (−360..360°, default 45), `length` (0..480 px, default 160), `color` (#000000), `shadow_opacity` (0..100%, default 80), `expansion` (0..50 px, default 0), `source_crop`, `crop_left`, `crop_right`, `enable_mask`, `show_mask`, `mask_shape` (Rectangle/Ellipse), `mask_position`, `mask_width`, `mask_height`, `mask_angle`, `mask_feather`, `invert_mask`, `composite_over_source`. See `marketplace.json` for labels, groups and descriptions.

## Presets

| Preset | Description |
| --- | --- |
| `classic_black` | 45°, 160 px, black, 80% opacity. |
| `hard_comic` | 45°, 220 px, near-black, 100% opacity, 2 px expansion. |
| `sunset_orange` | 30°, 260 px, orange, 65% opacity. |
| `soft_float` | 90° downward, 90 px, blue-gray, 45% opacity, 6 px expansion. |
| `upward_cutout` | −135°, 180 px, violet, source hidden (shadow only). |
| `crop_shadow` | Source Crop 0.25..0.75, 45°, 150 px. |
| `masked_violet` | Ellipse mask 70% × 70%, 40% feather, violet, 300 px at 60°. |
| `max_length` | 480 px cap showcase, 35°, dark gray, 90% opacity. |

## Approximations and limits

- **Documented**: 15 bundled presets (names not published), Angle, Length, Color, Shadow Opacity, Expansion (default 0, example 5), Source Crop (Enable Crop, Crop 1 and Crop 2), Mask (Enable Mask, Show Mask, Feather Size, Rectangle/Ellipse, position/dimension/angle, Invert) and Composite Over Source. All numerical defaults/ranges, preset names/looks, the exact matte/ray algorithm, dilation cross and mask math are clean-room.
- **Source Crop** is modeled as a normalized horizontal window `[crop_left, crop_right]`; the documented "Crop 1 / Crop 2 point locations" UI is represented by two normalized sliders.
- **Length cap 480 px**: the 7-pass propagation yields exact 32 px chunks, and the final shader supports at most 14 full chunks plus one partial chunk (480 px). Lengths beyond 480 clamp; shorter lengths are exact except sub-1-px lengths, which use one 1 px chunk with at most 1 px overlap at the source.
- **Ray sampling** uses bilinear pass filtering with clamped edges; shadows cast from elements touching the frame border can replicate along that border. The shadow is a hard alpha extrusion with no extra soft penumbra beyond mask feather and matte antialiasing.
- **Show Mask** outputs an opaque grayscale matte (not an overlay) and takes precedence over the shadow when Enable Mask is also on.
- **Fuel**: 7 named passes + final shader = the SDK maximum of 8 passes. Per pixel: pass 1 uses 1–5 alpha taps, passes 2–7 use 2 pass taps each (12 taps), and the final shader uses up to 15 reach-32 chunk taps (fewer for short lengths) plus 0 mask taps. Total is at most ~32 bilinear alpha/pass lookups per pixel across the pass chain, fixed by Length and independent of Angle. A 1 px nearest-cost-free identity is not possible because passes always run; for Length 0 the final shader skips all shadow taps. This is designed to fit the SDK 1.8.0 fuel budget `min(2B, 200M + px*1024)` at HD (capped at 2B), though the 8 full-frame passes make it heavier than single-pass effects; very large frames (4K) may approach the fuel ceiling. No host fuel override exists.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_long_shadow' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_long_shadow' --out 'D:\fx\ninocut-fx-test\wave2\universe_long_shadow\plugin.wasm' --json
```

License MIT. Original NinoCut DSL v3 implementation.
