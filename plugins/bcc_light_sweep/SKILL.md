---
name: mainfx-bcc-light-sweep
description: mainfx-bcc-light-sweep usage notes for the NinoCut MainFX suite.
---

# BCC Light Sweep

Use `com.themikudev.mainfx.bcc_light_sweep` for clean-room BCC Light Sweep: a linear light beam passes through `light_center` along `direction` with cone width, falloff and optional edge lighting.

- Sweep motion: animate `light_center` (normalized vec2, default [0.35, 0.5]) and/or `direction` (-180..180 deg). The beam is flat-topped across `center_percent` of `cone_width` (px) and falls off with `shape` (0 soft, 100 hard); along the beam it decays smoothly over `falloff_distance` px after the center.
- Strength and look: `intensity` (0..400%), `light_color`, `ambient_light` (100 = unchanged source base). Presets: `classic_light_sweep`, `diagonal_gold`, `blade_sweep`, `projector_slit`.
- Edge light: set `edge_intensity` > 0 (default 0 = off) and pick `edges_from` (Alpha, Luma, Red, Green, Blue), `edge_threshold`, `edge_pre_blur`, `edge_post_blur`, `edge_color` and `edge_color_mode` (Ignore = light color only, Mix = 50/50, Prefer = edge color wins where edges are strong); `cyan_edge_sweep` and `text_edge_gel` presets. Edges are directional along the beam and gated by the beam.
- Optional `--effect-input gel_matte=<image>` with `gel_matte` = Gel / Matte / Luma Matte modulates light color / alpha / luminance; Luma Gel is not available. Without the input all modes are identity.
- Finishing: `apply_mode` (Normal, Multiply, Screen, Overlay, Add, Soft Light) + `apply_mix`; `shadow_transparent` makes unlit areas transparent (`edges_only_view` shows raw edges via `view_edges_only`); `mix_with_original` blends back the source. `post_blur_quality` and `gpu_rendering` are parity-only.
- Beam profile, edge gating and gel semantics are clean-room approximations.
