---
name: mainfx-trapcode-trapcode-starglow
description: mainfx-trapcode-trapcode-starglow usage notes for the NinoCut MainFX suite.
---

# Trapcode Starglow

Use `com.themikudev.mainfx.trapcode_trapcode_starglow` for a star-shaped 8-direction highlight glow (single source input, no extra inputs).

- Pre-process: `threshold` 0..1 (0.55), `threshold_soft` 0..1 (0.15), `use_mask` (false), `mask_radius` 0..8192 px (400), `mask_feather` 0..4096 px (100), `mask_position` vec2 [0.5,0.5] normalized.
- Main: `input_channel` Lightness|Luminance|Red|Green|Blue|Alpha (Luminance), `streak_length` 0..4 (1; L = 0.55*min(W,H)*v*len_d px), `boost_light` 0..8 (1).
- Individual lengths `len_up`, `len_down`, `len_left`, `len_right`, `len_up_left`, `len_up_right`, `len_down_left`, `len_down_right` 0..4 (1; 0 disables a direction). Individual colors `col_*` = Color Map A|B|C (default A).
- Color maps `cmap_{a,b,c}_*`: `mode` One Color|3-Color Gradient|5-Color Gradient; swatches `one`, `high`, `midhigh`, `mid`, `midlow`, `shadow` (evaluated from t=0 at the glowing pixel to t=1 at the streak end).
- Shimmer: `shimmer_amount` 0..8 (0 = off), `shimmer_detail` 0..64 (8), `shimmer_phase` -100..100 revolutions (animate it), `shimmer_loop` (false) + `shimmer_revolutions` (2) for a seamless phase loop.
- Output: `transfer_mode` None|Normal|Add|Screen|Multiply|Overlay|Soft Light|Hard Light|Color Dodge|Color Burn|Darken|Lighten|Difference|Exclusion (Screen), `source_opacity` 0..100 (100), `starglow_opacity` 0..100 (100).
- Presets: white_star, white_cross, white_x, blue_star, red_star, chromatic_h, chromatic_star, magic_shimmer, warm_star, cold_heaven, soft_glow, prism_tri.
- Limits: single direct pass, 8 directions x 9 nearest taps (max 72 source reads/pixel); Hue/Saturation/Color/Luminosity transfer modes not exposed; many defaults are clean-room choices (see README).

- Fuel note: taps per direction capped at 5 (8x3=24 taps/px) instead of 9 so bright-frame presets such as soft_glow pass the 64x64 SDK 1.8.0 budget; verified all presets/default pass at 64x64 on CLI 1.8.0.

- Fuel note follow-up: taps reduced to 3 per direction (8x3=24 taps/px) so soft_glow passes the 64x64 budget.
