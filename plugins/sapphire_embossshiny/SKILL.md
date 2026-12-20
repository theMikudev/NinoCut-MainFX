---
name: mainfx-sapphire-embossshiny
description: mainfx-sapphire-embossshiny usage notes for the NinoCut MainFX suite.
---

# EmbossShiny

Use `com.themikudev.mainfx.sapphire_embossshiny` (Sapphire 2027 EmbossShiny, clean-room remake) to emboss footage with directional diffuse lighting plus specular highlights driven by a bump map.

- Bump map: by default the source's own luminance is the relief map (Sapphire Bumps = None). For an external map enable `use_bumps_input` and pass `--effect-input bumps=<png>` (only straight luminance is used).
- Lighting: `light_dir` (vec2, default [-0.5, 0.361]; X+ = right, Y+ = down), `brightness` (0..10, default 1), `light_color` (default #ffffff).
- Highlights: `hilight_brightness` (0..1, default 0.8) scales the Blinn-Phong specular; `hilight_size` (0.1..4, default 0.5) sets exponent = 8 / size (smaller = tighter glints, larger = broader sheen).
- Bumps: `bumps_scale` (-10..10, default 1; negative makes dents), `bumps_threshold` (0..4, default 0), `bumps_smooth` (0..50 px Gaussian sigma, default 0.01), `subpixel_smooth` (default true; bilinear vs integer blur taps).
- Matte: enable `use_matte` and pass `--effect-input matte=<png>`; `matte_use` Luma (default) or Alpha, `blur_matte` 0..50 px, `invert_matte` (default false).
- Opacity: Normal (default), All Opaque (alpha 1), As Premult. Crop: `crop_top`/`crop_bottom`/`crop_left`/`crop_right` (px) make the outside transparent. `show_light_dir` is an inert widget toggle.
- Presets: `documented_defaults`, `wet_chrome`, `soft_gold_gloss`, `deep_emboss_glint`, `cool_side_sheen`, `bumps_map_relief` (needs bumps input), `matte_luma_glossy` (needs matte input), `opaque_fast_crop`.
- Animate `light_dir`, `brightness`, `bumps_scale`, `bumps_smooth`, `hilight_brightness`, `hilight_size`, `blur_matte` and crop values with keyframes to sweep the light or animate gloss. Output stays premultiplied RGBA8, same dimensions.
- Clean-room approximations: diffuse uses elevation 0.35 and specular is Blinn-Phong with exponent 8 / Hilight Size; the original internal lighting model is undocumented. Cost is constant per pixel (3 passes + shader).
