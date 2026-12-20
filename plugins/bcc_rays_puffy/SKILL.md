---
name: mainfx-bcc-rays-puffy
description: mainfx-bcc-rays-puffy usage notes for the NinoCut MainFX suite.
---

# BCC Rays Puffy

Use `com.themikudev.mainfx.bcc_rays_puffy` for clean-room BCC Rays Puffy: soft, puffy light rays that spread radially from `light_source` ([0.5, 0.42], normalized vec2) and take their energy from a chosen source channel.

- Rays: `intensity` (0..400%, default 140), `ray_length` (10..400%, default 140), `ray_style` Detailed (12 narrow taps) or Fat (8 wide taps), `look` (Custom, Soft, Bright, Tight, Wide). Animate `light_source` and `intensity` for moving flares. `holdout_radius` (percent of source-to-corner distance; positive = dark disc around source, negative = earlier attenuation), `extend_rays` (bright-biased taps), `contract_rays` (radial compression).
- Source channel: `light_from` = Luma, Red, Green, Blue, Luma Inverse, Unmultiplied Luma, Alpha, Luma Edges, Alpha Edges. `source_threshold` subtracts from channel values inside the light; `light_threshold`, `source_opacity`, `light_opacity`, `mix_with_original` control the composite.
- Color: `color` = Colorize (gradient sampled by light level; `color_preset` overrides `gradient` with Warm Fire, Cool Ice, Gold, Magenta Dream, Emerald), Image (optional `--effect-input color_source=<image>`, else source pixels), Light Matte / Inverse Light Matte (opaque grayscale diagnostics), Alpha (light creates/composites alpha), View Source (chosen channel).
- Texture: `texture_intensity`, `stringiness`, `string_softness`, `string_seed`, `string_morph_rate`, `shimmer_intensity`, `shimmer_detail`, `shimmer_rotate`, `shimmer_seed`, `shimmer_morph_rate`, `expand_source`; morph rates use `time` in seconds.
- Finishing: `apply_mode` (Normal, Multiply, Screen, Overlay, Add, Soft Light). Presets: `soft_puff`, `detailed_bloom`, `fat_gold`, `image_rays`, `stringy_shimmer`, `light_matte`, `cool_ice_rays`.
- `reduce_flicker` and `gpu_rendering` are parity-only. Tap march, textures and colorize palettes are clean-room approximations.
