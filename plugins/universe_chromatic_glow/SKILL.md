---
name: mainfx-universe-chromatic-glow
description: mainfx-universe-chromatic-glow usage notes for the NinoCut MainFX suite.
---

# Chromatic Glow

Clean-room remake of Universe Chromatic Glow (com.themikudev.mainfx.universe_chromatic_glow, catalog fx-rg-universe-chromatic-glow): rainbow-like multi-chromatic glow for titles and bright areas, with sharp-edged highlights when Glow Radius is near 0.

## Controls and defaults

- Threshold 0..1 (default 0.5), Highlight Cutoff 0..1 (0.2), Threshold Blur 0..10 (1.2), Show Threshold (off). Effective threshold = threshold * (1 - 0.75*highlight_cutoff).
- Intensity 0..5 (1), Boost 0..100 (10; gain = 1 + boost*0.04), Glow Radius 0..100 (25; sigma = radius*0.4 px).
- Radius X/Y 0..10 (2 / 1; red +4 px/unit, blue -4 px/unit), RGB Split H/V -100..100 (0; red +0.6 px/unit, blue -0.6), per-channel Shift H/V -200..200 px.
- Color From Source 0..100% (75; 0 leaves an 8% neutral residual), Tint (default #ffffff), Tint Strength 0..100% (0).
- Red/Green/Blue groups: Shift H/V, Blur H/V 0..100 (adds 0.5 px sigma per unit), Mix 0..200% (100).
- Blend with Original 0..100% (100), Blend Mode (default Screen, 13 modes).
- Mask: use_mask off; show_masked_area off; mask_shape Ellipse; mask_position [0.5,0.5]; mask_width 600 / mask_height 400 px; link off; mask_radius 0 px; mask_rotation 0; feather_mask 20%; feather_direction -100..100 (0); invert_mask off.

## Presets

- rainbow_gleam - Rainbow Gleam style: radius_x 4.5, rgb_split_h 15, radius 35, Screen.
- neon_cyan_magenta - cyan tint + opposing red/blue shifts.
- prism_split - rgb_split_h 70, radius_x 8, radius_y 3.
- soft_rainbow - low threshold, Threshold Blur 3, Soft Light blend.
- red_blue_haze - large red/blue vertical offsets with channel blur 30.
- golden_halo - golden tint at 65% strength.
- masked_rainbow - elliptical feathered mask, 520x520 px, feather 45%.
- boost_bloom - Boost 100, Add blend.

## Tips

- Keep Radius X/Y at 0 and RGB Split at 0 for a stacked white-ish glow; raise Radius X (and/or RGB Split H/V) for the multi-chromatic rainbow fringe.
- For sharp-edged neon highlights use Glow Radius 0 with small blurs; raise Glow Radius to 35-60 for diffuse rainbow glows.
- Tint is multiplicative and strength-blended: tint_strength 0 is neutral; Tint Strength 35-65 gives strong color casts.
- To add glow on top of footage use Blend Mode Screen/Add with blend_with_original 100; set blend_with_original 0 for the glow layer alone.
- Fuel: 7 passes + shader (max 8), 5 nearest taps per channel pass (30) plus 8 reads in the shader; constant per pixel. Build-only validation; no CLI renders were run.