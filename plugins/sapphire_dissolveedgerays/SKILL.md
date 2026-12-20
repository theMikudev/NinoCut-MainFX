---
name: mainfx-sapphire-dissolveedgerays
description: mainfx-sapphire-dissolveedgerays usage notes for the NinoCut MainFX suite.
---

# DissolveEdgeRays

Use `com.themikudev.mainfx.sapphire_dissolveedgerays` for a dissolve with animated edge rays. Required input: `--effect-input to=<image>`.
- `progress` 0..1; exact early-outs return source at 0 and `to` at 1 (Show=Edges preview bypasses them). `transition_dir` reverses; `auto_trans=true` ramps by sequence frame. `dissolve_speed` 1..10 (default 3) accelerates the clip mix; rays still pulse over the whole transition.
- Rays: `rays_center` vec2, `rays_center_speed`, `rays_center_angle`, `rays_length` (0.75), per-channel `length_red/green/blue`, `reverse_rays`, `rays_shrink`, `rays_brightness` (8), `rays_fade`, `rays_color`, `enable_dark_rays`, `bias_outer_bright`.
- Source: `edge_thickness` (0.022), `edge_brightness`, `edge_subpixel`, `rays_from_alpha`, `shimmer_amp` (0.5), `shimmer_freq` (40), `shimmer_seed`, `shimmer_shift/speed`. Blur/Res: `blur_rays`, `blur_rays_rel`, `rays_res` Full|Half|Quarter. Atmosphere: `atmosphere_amp/freq/detail/speed`.
- Output: `affect_alpha`, `source_opacity`, `opacity` Normal|All Opaque|As Premult, `show` Result|Edges.
- Presets: start, quarter_default, half_defaults, half_blue_fringe, half_dark_rays, half_atmosphere, half_soft_blur, three_quarter_fast, reverse_half, edges_preview, full.
- Limits: 3 passes; edge gradient 4 neighbours; 8-tap radial ray march (+ optional 8-tap reverse); 3x3 rays-only blur; no state, no unbounded loops. Rays Res Half/Quarter add slight blur instead of lowering ray resolution. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolveedgerays --effect-preset half_atmosphere --effect-input to=shot2.png`.
