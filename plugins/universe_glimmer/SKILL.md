---
name: mainfx-universe-glimmer
description: mainfx-universe-glimmer usage notes for the NinoCut MainFX suite.
---

# Glimmer

Clean-room remake of Universe - Glimmer (catalog `fx-rg-universe-glimmer`, Blurs and Glows). Use `com.themikudev.mainfx.universe_glimmer` for colorful twinkling star glints on lights, beauty shots, titles and music videos.

## Key parameters
- Driver: `input_channel` Luminance (default) / Lightness / Red / Green / Blue / Alpha; `threshold` 0..100% (default 85) + `threshold_softness` 0..100% (default 10). Threshold 100 / Softness 3 keeps only the hottest spots (documented tip).
- Overall: `streak_length` px (default 120), `boost_light` 0..10 (default 2, gain = boost*0.30), `rotation` degrees, `legacy_mode`.
- Streaks 1-6: `streakN_enable` (1-3 on, 4-6 off by default), `streakN_map` Colormap A/B/C, `streakN_intensity` 0..3, `streakN_angle` (defaults -45, 45, 0, 90, -22.5, 67.5), `streakN_length_a/b` 0..200%, `streakN_hue_shift` -180..180 degrees.
- Color maps: gradient params `colormap_a` (warm gold), `colormap_b` (cool blue), `colormap_c` (magenta/violet): Highlight at 0, Midtone at 0.5, Shadow at 1.
- Shimmer: `shimmer_amount` 0..500, `shimmer_scale` 1..1000%, `shimmer_complexity` 1..8, `shimmer_scroll_x/y` -500..500 (animate), `shimmer_animation_speed` 0..20, `shimmer_loop_duration` sec.
- Mask: `show_masked_area`, `mask_shape` Elliptical/Rectangular (default Rectangular full frame Point A [0,0]..Point B [1,1]), `point_a`, `point_b`, `mask_radius` 0..100, `mask_feather` 0..100, `feather_direction` -100..100, `invert_mask`, `mask_alpha` (default false).
- Composite: `glimmer_opacity`, `source_opacity`, `blend_mode` Normal/Add/Screen/Overlay/Soft Light/Multiply/Lighten/Darken (default Add).

## Presets
`golden_sparkle`, `prism_star`, `six_point_crown`, `soft_twinkle`, `neon_burst`, `masked_center`, `hot_green_streak`.

## Clean-room notes
- 5-tap ray gathering per streak (center + 2 taps per half), so thin isolated highlights may twinkle instead of drawing continuous lines; Shimmer hides it. Defaults for angles, colour stops, threshold/softness, boost gain and mask geometry, the 5-tap kernel and blend list are clean-room choices. No extra inputs. See README.md for formulas and fuel notes.
- For subtle title sparkle use `soft_twinkle`; for dramatic stars raise `boost_light` and `streak_length` or enable streaks 4-6 (`six_point_crown`).

- Fuel note: source taps in all streaks use nearest sampling (filter 0) and Shimmer fbm is evaluated only when the gate weight is nonzero; verified all presets/default pass at 64x64 on CLI 1.8.0 (six_point_crown fixed from fuel exhaustion).
