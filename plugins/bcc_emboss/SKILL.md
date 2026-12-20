---
name: mainfx-bcc-emboss
description: mainfx-bcc-emboss usage notes for the NinoCut MainFX suite.
---

# BCC Emboss

Use `com.themikudev.mainfx.bcc_emboss` to turn an image into a solid-color embossed relief lit from a chosen direction.

- `emboss_channel`: Alpha, Luma (default), Red, Green, Blue. `direction` (deg, default 135; 0 = light from top, clockwise; `--effect-preset top_light` uses 0). `intensity` (0..4, default 1) scales the directional gradient.
- `highlight_color` (default #ffffff), `shadow_color` (default #000000), `highlight_balance` (-100..100; positive adds highlights, negative adds shadows). Flat areas blend 50/50 between highlight and shadow colors when balance is 0.
- `pre_blur` (0..16 px, default 0): nearest sampling offset along the light vector is `1 + pre_blur` px (rounded per axis); higher values reduce detail/noise.
- `reduce_flicker`: Off (default), 1-2-1, 2-3-2, 1-1-1 vertical deflicker applied to the lit emboss RGB.
- `apply_mode` (Normal default, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference), `apply_mix` (0..100, default 100; 0 = Normal), `mix_with_original` (0 = full emboss, 100 = original).
- Presets: `classic_emboss`, `soft_relief`, `gold_emboss`, `metallic_screen`, `deflicker_1_2_1`, `alpha_emboss`, `half_mix`, `top_light`.
- Fuel: single shader, nearest taps only. Luma (default) uses 6 source fetches, Alpha/Red/Green/Blue use 2, per evaluated vertical position; Reduce Flicker Off evaluates 1 position, On evaluates 3. Verified OK at 64x64 (default); default exceeds the fuel budget at 512x288 and 1920x1080, so prefer 64x64 or small node-effect regions, or a single-channel Emboss Channel (2 taps) on larger frames.
- Output: premultiplied RGBA8 at source dimensions with source alpha preserved. Clean-room approximation, not pixel-identical to Continuum.
