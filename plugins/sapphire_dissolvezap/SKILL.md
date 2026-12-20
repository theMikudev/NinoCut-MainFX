---
name: mainfx-sapphire-dissolvezap
description: mainfx-sapphire-dissolvezap usage notes for the NinoCut MainFX suite.
---

# DissolveZap

Use `com.themikudev.mainfx.sapphire_dissolvezap` for a dissolve with expanding animated lightning bolts. Required input: `--effect-input to=<image>` (source = outgoing first clip, `to` = incoming second clip).

- `progress` 0..1; `transition_dir` "Dissolve Off to Bg" (default) or "Dissolve On from Bg"; `auto_trans=true` ramps by frame position. Exact effective progress 0/1 returns raw source/to with no lightning.
- Dissolve: `dissolve_speed` default 5 (1..10); cross-fade ratio = clamp((q-0.5)*speed+0.5, 0, 1). Storm envelope `sin(pi*q)` peaks at q=0.5 over the whole transition.
- Bolts: `max_bolts` default 35 (clean-room cap 40; docs range 1..500), `start`/`end` [0,0] offsets in 0.5*min(W,H) units, `vary_endpoint` default 1.4 (0..8) random endpoint disk radius, `bolt_width` default 0.112 (0.001..2; core half-width = width*0.10*0.5*minwh), `branchiness` default 5 (0..20; branch probability = value/20, one branch max), `start_offset` default 0, `length` default 1 (both 0..1 draw range), `rand_seed` default 0 (0..10000).
- Look: `zap_bright` 1, `zap_color` #ffffff, `zap_glow_bright` 2, `zap_glow_color` #8080ff, `zap_glow_width` 0.224 (glow radius = width*0.25*minwh + hw), `bg_glow_bright` 8, `bg_glow_color` #ffffff, `bg_glow_width` 0.4 (5-tap cross at 0.5*minwh*width, input-derived luma^2 bloom). `affect_alpha` default 1 (0..4) adds lightning/bloom opacity.
- Presets: start, quarter_build, half_defaults, half_slow_dissolve, half_dense_branches, half_thick_bolts, half_violet_storm, half_partial_strike, reverse_quarter, three_quarter, full.
- Limits/fuel: geometry pass fills at most 116 segments once at pixel (0,0); final shader scans active segments with nearest capsule distance (max-combined, no blow-out) plus a fixed 5-tap bloom only when Bg Glow Bright > 0. If fuel is tight on large frames, reduce Max Bolts/Branchiness or set Bg Glow Bright 0. No adaptive filter, motion blur, on-screen widgets, or shared mask/Mocha/OCIO controls. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvezap --effect-preset half_defaults --effect-input to=shot2.png`.

- Fuel note: segment table capped at 116 segments (was 128) so `half_dense_branches` passes the 64x64 SDK 1.8.0 budget; verified default + all presets pass at 64x64 on CLI 1.8.0.
