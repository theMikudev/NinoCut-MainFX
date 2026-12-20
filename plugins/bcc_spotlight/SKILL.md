---
name: mainfx-bcc-spotlight
description: mainfx-bcc-spotlight usage notes for the NinoCut MainFX suite.
---

# BCC Spotlight

Use `com.themikudev.mainfx.bcc_spotlight` for clean-room BCC Spotlight: a 3D cone spotlight aimed across the image with edge lighting and gel-matte support.

- Rig: `light_source` ([0.5, 0.15]) and `target` ([0.5, 0.58]) are normalized vec2 points; `displace_light` moves both together. Animate the points for moving follow-spots. `light_elevation` (0..100%, default 50) tilts the cone from stretched ellipse to near-circular pool; `light_cone_width` (5..170 deg, default 55) is the full cone angle; `edge_falloff` (default 35) softens the penumbra.
- Shape and strength: `intensity` (0..400%, default 110), `light_color`, `center_falloff` (positive = hot center, negative = ring, e.g. -75), `ambient_light` (100 = unchanged base, 0 = darkened before lighting), `ambient_follow` (100 = light color replaces ambient where lit).
- Edge light: set `edge_intensity` > 0 (default 0 = off) with `edges_from` (Luma, Alpha, Red, Green, Blue), `edge_threshold`, `edge_pre_blur`, `edge_post_blur`, `edge_color` and `edge_color_mode` (Ignore / Mix / Prefer); edges are gated by the pool geometry. `view_edges_only` shows the raw edge map.
- Optional `--effect-input gel_matte=<image>` with `gel_matte` = Gel / Matte / Luma Gel / Luma Matte shapes or colors the light; without the input all modes are identity.
- Finishing: `apply_mode` + `apply_mix`, `shadow_transparent` (unlit areas transparent), `mix_with_original`. Presets: `classic_spot`, `tight_beam`, `soft_pool`, `ring_spot`, `warm_tungsten`, `cool_edge_light`, `shadow_pool`, `luma_gel_spot`.
- `post_blur_quality`, `best_quality_gel`, `gpu_rendering` are parity-only. Cone rig, falloff curves and gel semantics are clean-room approximations.
