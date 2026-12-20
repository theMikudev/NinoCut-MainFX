---
name: mainfx-universe-ecto
description: mainfx-universe-ecto usage notes for the NinoCut MainFX suite.
---

# Ecto

Clean-room remake of Universe Ecto (`com.themikudev.mainfx.universe_ecto`, catalog `fx-rg-universe-ecto`): ghostly, electric or fiery animated glow around text/alpha sources and imagery. Output `rgba8`, same dimensions, premultiplied.

## Controls and defaults

- **Source**: `unmult` (off), `tint` (#8fd8ff) with `tint_strength` 0..100% (0), `preserve_luma` (off), `distort_source` 0..100% (50), `distort_detail` 0..100% (20; 0 = no source distortion).
- **Glow**: `glow_intensity` 0..10 (5; exponential radius, 0 = off), `distortion` 0..100% (50), `size` 1..100% (50), `inner_color` (#66d9ff), `outer_color` (#3a4dff), `glow_color_from_source` 0..100% (0).
- **Glow Settings**: `contrast` 0..100% (50 neutral), `inner_thickness` / `outer_thickness` 0..2 (1), `fill` 0..100% (100; 0 = no glow), `inner_intensity` / `outer_intensity` 0..200% (100), `spill_width` 0..5 (1; 0 = no spill), `spill_intensity` 0..10 (1), `spill_source` = Inner Color / Outer Color / Source, `spill_soften` 0..100% (50; 0 = most bleed), `noise` 0..100% (0), `offset_position` vec2 [0.5,0.5], `internal_blend` = Normal / Screen (default) / Multiply / Add / Darken / Lighten.
- **Distortion Settings**: `pattern` = Clouds (default) / Plasma / Electric / Brimstone; `complexity` int 1..8 (4 octaves); `scale` 1..100% (35; high = fewer, larger fractals); `detail` 1..500% (231); `aspect` 0.05..10 (1).
- **Animation**: `direction` -360..360 deg (90), `flow` -100..100 (24), `evolution` 0..100% (71), `pulse_speed` 0..100 (5), `pulse_intensity` 0..100% (0).
- **Mask**: `use_mask` (off), `mask_shape` Ellipse/Rectangle, `mask_position` [0.5,0.5], `mask_width` 600 px, `mask_height` 400 px, `mask_angle` 0, `feather_size` 0..100% (25), `mask_invert` (off), `mask_spill` (off; hides unmasked source/spill).
- **Remaining**: `glow_opacity` 0..100% (100), `source_opacity` 0..100% (100), `blend_mode` = Normal (default) / Screen / Multiply / Add / Darken / Lighten, `glow_behind` (true).

## Presets

- `ghost_blue` (default ghost aura), `flame_outline` (fiery outline, pulsing), `lightning` (Electric pattern, Spill Width 2 / Intensity 1), `phantom` (violet screen aura), `proton_beam` (lime/teal additive spill), `infection` (masked plasma glow with Mask Spill), `ghost_wind` (stretched pale wind, Lighten front glow).

## Tips

- For text on transparent PNG or black+Unmult, glow builds from alpha and bright color; for opaque footage, brighter areas emit more glow.
- Use `blend_mode` = Screen or Add with `glow_behind` = false for light flares; keep Normal + `glow_behind` = true for drop-shadow-like auras (pair with `noise` and `offset_position`).
- Animate `flow`, `evolution` and `pulse_intensity` for dancing flames; `complexity` 1-2 with Electric gives simple lightning-like shapes (documented Outline example).
- Clean-room: 9-tap nearest ring glow, density-mapped Inner/Outer colors, two-field displacement warp, original pattern formulas; complexity clamps to 8 octaves.
- Fuel: 2 fractal field evaluations (up to 8 octaves) + 9×4 nearest glow taps + 4 source reads per pixel at defaults.
