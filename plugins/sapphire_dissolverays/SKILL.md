---
name: mainfx-sapphire-dissolverays
description: mainfx-DissolveRays usage notes for the NinoCut MainFX suite.
---

# DissolveRays

Use `com.themikudev.mainfx.sapphire_dissolverays` for transitions between source (first clip) and required image input to (second clip). Required input: `--effect-input to=<image>`.
- `mode` Light Rays|Dark Rays; `progress` 0..1 with exact 0/1 early-outs returning source/`to`; `transition_dir` reverses; `auto_trans=true` ramps by frame; `dissolve_speed` 1..10 accelerates only the clip mix while rays span the full transition.
- Rays: `rays_center` vec2, `rays_center_speed` (0.2), `rays_center_angle` (0), `rays_length` (0.75), `length_red/green/blue`, `reverse_rays`, `rays_shrink`, `rays_brightness` (8), `rays_darkness` (8), `rays_fade` (1), `rays_color`, `dark_rays_color`, `bias_outer_bright`.
- Ray source: `threshold` (0.5), `threshold_add_color`, `shimmer_amp` (0.5), `shimmer_freq` (40), `shimmer_seed`, `shimmer_shift/speed`, `rays_from_alpha`, `use_source_chroma`; atmosphere `atmosphere_amp/freq/detail/speed`.
- Output / filtering: `blur_rays`, `blur_rays_rel`, `rays_res` Full|Half|Quarter (Half/Quarter add 0.35/0.7 blur units), `affect_alpha`, `source_opacity`, `opacity` Normal|All Opaque|As Premult.
- Fuel: 4 passes, no state; 8 radial taps + optional 8 reverse taps (up to 48 nearest pass reads), 5-tap rays-only blur, fBm capped at 4 octaves. Approximate visual remake, not bit-exact.
- Presets: start, quarter_default, half_defaults, half_blue_fringe, half_dark_rays, half_dark_tinted, half_reverse_long, half_dusty, half_soft_blur, three_quarter_fast, reverse_half, full.
- Presets: start, quarter_default, half_defaults, half_blue_fringe, half_dark_rays, half_dark_tinted, half_reverse_long, half_dusty, half_soft_blur, three_quarter_fast, reverse_half, full.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolverays --effect-preset half_defaults --effect-input to=shot2.png`.
