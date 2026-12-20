---
name: mainfx-bcc-reverse-spotlight
description: mainfx-bcc-reverse-spotlight usage notes for the NinoCut MainFX suite.
---

# BCC Reverse Spotlight

Use `com.themikudev.mainfx.bcc_reverse_spotlight` for clean-room BCC Reverse Spotlight: draw the lit region with two points and the effect derives the spotlight rig (source, target, cone).

- Region: `near_corner` ([0.42, 0.32]) and `far_corner` ([0.58, 0.72]) are normalized vec2 points (nearest/farthest from the light); `displace_light` shifts the derived rig. Animate either corner to move or reshape the pool.
- Shaping: `light_elevation` (0..100%, default 50; low = stretched ellipse, high = rounder), `light_squeeze` (0..100%, default 100 = circular source directly above center; lower narrows the ellipse and weakens the light via attenuation), `edge_falloff` (penumbra), `center_falloff` (positive = hot center, negative = ring, e.g. -75), `intensity` (0..400%, default 120), `light_color`.
- Ambient: `ambient_light` (100 = unchanged source base) and `ambient_follow` (100 = light color replaces ambient inside the lit region).
- Edge light: `edge_intensity` > 0 (default 0 = off), `edges_from` (Luma, Alpha, Red, Green, Blue — use Alpha for text/cutouts), `edge_threshold`, `edge_pre_blur`, `edge_post_blur`, `edge_color`, `edge_color_mode` (Ignore / Mix / Prefer); `view_edges_only` shows the raw edge map.
- Optional `--effect-input gel_matte=<image>` with `gel_matte` = Gel / Matte / Luma Gel / Luma Matte shapes or tints the light; identity when omitted.
- Finishing: `apply_mode` + `apply_mix`, `shadow_transparent`, `mix_with_original`. Presets: `classic_region`, `soft_ellipse`, `circle_pool`, `ring_region`, `warm_region`, `cool_edge_text`, `transparent_region`, `luma_gel_region`.
- `post_blur_quality`, `best_quality_gel`, `gpu_rendering` are parity-only. Region-to-cone derivation, attenuation and falloff curves are clean-room approximations.
