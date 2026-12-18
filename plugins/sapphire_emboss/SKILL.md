---
name: mainfx-sapphire-emboss
description: mainfx-sapphire-emboss usage notes for the NinoCut MainFX suite.
---

# Emboss

Use `com.themikudev.mainfx.sapphire_emboss` (Sapphire 2027 Emboss, clean-room remake) to emboss footage with directional lighting driven by a bump map.

- Bump map: by default the source's own luminance is the relief map (Sapphire Bumps = None). For an external map enable `use_bumps_input` and pass `--effect-input bumps=<png>` (only luminance is used).
- Lit controls: `light_dir` (vec2, default [-0.5, 0.361]; X+ = right, Y+ = down), `brightness` (0..10, default 1), `light_color` (default #ffffff).
- Bumps controls: `bumps_scale` (-10..10, default 1; negative inverts bumps to dents), `bumps_threshold` (0..4, default 0; flattens dark bumps), `bumps_smooth` (0..50 px Gaussian sigma, default 0), `subpixel_smooth` (default true; bilinear vs integer blur taps).
- Matte controls: enable `use_matte` and pass `--effect-input matte=<png>`; `matte_use` Luma (default) or Alpha, `blur_matte` 0..50 px, `invert_matte` (default false).
- Opacity: Normal (default), All Opaque (alpha 1), As Premult (lights premultiplied RGB, keeps alpha). Crop: `crop_top`/`crop_bottom`/`crop_left`/`crop_right` (px) make the outside transparent.
- Presets: `default_relief`, `smooth_bumps`, `deep_emboss`, `warm_gold_light`, `cool_side_light`, `bumps_map_relief` (needs bumps input), `matte_luma_soft` and `matte_alpha_inverted` (need matte input), `premult_opacity`, `opaque_fast`, `cropped_center`, `smooth_intense_gold`.
- Animate `light_dir`, `brightness`, `bumps_scale`, `bumps_smooth`, `blur_matte` and crop values with keyframes to sweep the light or animate relief. Output stays premultiplied RGBA8, same dimensions.
