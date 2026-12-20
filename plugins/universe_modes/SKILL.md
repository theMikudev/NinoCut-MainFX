---
name: mainfx-universe-modes
description: mainfx-universe-modes usage notes for the NinoCut MainFX suite.
---

# Modes

Clean-room remake of Universe Modes (`com.themikudev.mainfx.universe_modes`, catalog `fx-rg-universe-modes`): a flexible two-layer blend tool mixing two of 21 blend modes, optional background input, color-space routing, linear processing and custom channel equations.

## Inputs

- `background` (role background, optional): pass with `--effect-input background=bg.png`. Off by default it falls back to the source itself (self-blend).

## Controls and defaults

- `blend_mode_a`, `blend_mode_b`: 21 modes each (Normal default; Darken, Multiply, Color Burn, Add, Lighten, Screen, Color Dodge, Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Difference, Exclusion, Subtract, Hue, Saturation, Color, Luminosity). Non-animatable.
- `mix_ab`: 0..100, default 50. 0 = all A, 100 = all B. Animatable.
- `fg_intensity`, `bg_intensity`: 0..2, default 1. Animatable.
- `swap_fg_bg`, `stretch_background`, `linear`: toggles.
- `input_color_space`: RGB, RGB to HSL, RGB to YUV, HSL to RGB, YUV to RGB, RGB to Lightness, RGB to Luminance. `output_color_space`: Pass Through plus the same six transforms.
- Custom Blend group (off by default): `custom_enable`, `initial_value`, `initial_operator`, `combine_rgb`, and per-channel `r_*`, `g_*`, `b_*` source, source multiplier, operator (Add/Subtract/Multiply/Divide/Less Than/Greater Than/min/max), destination and destination multiplier.
- `show_equations`: diagnostic bottom strip with red/green/blue bars for mode A, mode B and custom-on.

## Presets

- `normal_identity` - neutral Normal/Normal (fast identity).
- `screen_add`, `hard_vivid`, `multiply_burn`, `color_luminosity`, `linear_overlay_soft`, `swapped_glow`, `custom_channel_shift`, `yuv_blend`.

## Tips

- `color_luminosity` swaps hue/saturation and brightness between layers; `yuv_blend` blends in YUV space.
- Use `swapped_glow` with a background input and `stretch_background` to fit a differently sized layer.
- Animatable intensity and mix controls can be keyframed; blend modes, color spaces and custom selectors are static enums.
- Fuel: one pass, no loops, up to 4 bilinear background fetches; transparent and neutral-default pixels early-out.
