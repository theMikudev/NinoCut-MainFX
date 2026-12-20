---
name: mainfx-bcc-rays-radiant-edges
description: mainfx-bcc-rays-radiant-edges usage notes for the NinoCut MainFX suite.
---

# BCC Rays Radiant Edges

Use `com.themikudev.mainfx.bcc_rays_radiant_edges` for clean-room BCC Rays Radiant Edges: detects edges, blooms them and radiates the edge light as puffy rays from `light_source` ([0.5, 0.45], normalized vec2).

- Edges: `edges_from` = Luma, Red, Green, Blue, Alpha (use Alpha for text/cutout layers); `edge_intensity` (0..400%, default 150), `smooth_details` (px sample spacing, default 1), `bloom` (px Gaussian sigma*2, default 6), `reduce_grit` (0..100%, noise floor, default 10). `light_over_edges` (default true) also composites the tinted bloomed edge map under the rays.
- Rays: `intensity` (0..400%, default 160), `ray_length` (10..400%, default 150), `ray_style` Detailed (14 taps) / Fat (9 wide taps), `look` (Custom, Soft, Bright, Tight, Wide), `holdout_radius` (-100..100% of source-to-corner distance), `extend_rays` (bright-biased taps), `contract_rays` (radial compression). Animate `light_source` and `intensity` for animated edge rays.
- Color: `edge_color` tints all ray light and the direct edge layer. `color` = Colorize (gradient sampled by light level; `color_preset` overrides `gradient` with Warm Fire, Cool Ice, Gold, Magenta Dream, Emerald), Image (optional `--effect-input color_source=<image>`, else source pixels), Light Matte / Inverse Light Matte (opaque grayscale), Alpha (grows compositing alpha), View Source (chosen channel).
- Apply/composite: `apply_mode` None (rays only, or rays + direct edges when `light_over_edges` is on), Normal, Multiply, Screen, Overlay, Add, Soft Light; `source_threshold`, `light_threshold`, `source_opacity`, `light_opacity`, `mix_with_original`.
- Texture: `texture_intensity`, `stringiness`, `string_softness`, `string_seed`, `string_morph_rate`, `shimmer_intensity`, `shimmer_detail`, `shimmer_rotate`, `shimmer_seed`, `shimmer_morph_rate`, `expand_source`.
- Presets: `radiant_blue`, `neon_edges`, `soft_bloom_edges`, `text_alpha_glow`, `gritty_comic`, `image_edge_colors`, `light_only_edges`, `edge_matte`. `reduce_flicker` and `gpu_rendering` are parity-only; edge detection, bloom and ray march are clean-room approximations.
