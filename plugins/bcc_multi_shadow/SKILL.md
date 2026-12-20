---
name: mainfx-bcc-multi-shadow
description: mainfx-bcc-multi-shadow usage notes for the NinoCut MainFX suite.
---

# BCC Multi-Shadow

Use `com.themikudev.mainfx.bcc_multi_shadow` to cast three independent, colorable shadows with shared master controls under a source (Continuum BCC Multi-Shadow, BCC Stylize). Five prep passes (source matte, pre blur, edges/cartoon edges, post blur) plus final compositing shader.

## Key parameters (49 total)
- Source Edges Group: `shadows_from` Alpha | Luma | Alpha Edges | Luma Edges | Alpha Cartoon Edges | Luma Cartoon Edges (default Alpha); `cartoon_thickness` 0..100 (default 50; gradient gain value/50); `edge_pre_blur` 0..100 px (3-tap, 0 = copy); `edge_post_blur` 0..100 px (5-tap, 0 = copy); `cartoon_threshold` 0..1 (default 0.2); `edge_intensity` 0..100 (default 50; gradient multiplier value/50).
- Master Controls: `master_distance` 0..500, `master_intensity` 0..100 (default 100), `master_angle` -360..360, `master_softness` 0..100, all additive/scaling as documented; `master_gamma` 0.1..4 (default 1; effective gamma = master + shadow - 1); `blur_quality` Pyramid | Pyramid Smoother | Gaussian Low | Gaussian Medium | Gaussian High | Gaussian Higher | Gaussian Highest (compact 5/9-tap kernels, default Gaussian Low); `shadow_noise_on` (default false).
- Shadow Noise Group: `noise_master_intensity` 0..100 (default 50), `noise_density` 0..100 % (default 100), `noise_blur` 0..100 px (default 0; radius value/4, 5-tap cross), `seed` int 0..100000 (default 1), `auto_animate` (default false; frame*37 seed drift).
- Source: `source_opacity` 0..100 % (default 100), `source_apply_mode` 12 modes (default Normal), `source_apply_mix` 0..100 % (default 0).
- Shadow 1 / 2 / 3: `shadowN_on`, `shadowN_distance` 0..500, `shadowN_intensity` 0..100, `shadowN_angle` -360..360, `shadowN_color`, `shadowN_softness` 0..100, `shadowN_gamma` 0.1..4, `shadowN_noise` 0..100. Shadows 1 and 2 add `shadowN_apply_mode` (12 modes, default Normal) and `shadowN_apply_mix` 0..100 %.
- Apply modes (Shadows 1/2, Source): Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference, Exclusion, Color Dodge.

## Presets
`classic_triple`, `soft_title`, `hard_graphic`, `neon_glow`, `long_shadows`, `cartoon_edges`, `noisy_shadows`, `alpha_edges`.

## Notes
- Composite order bottom-to-top: Shadow 3 (Normal) -> Shadow 2 -> Shadow 1 -> Source. Shadows 1/2 blend layer color with the backdrop using Apply Mode/Mix, then source-over with shadow alpha. Source does the same over the stack.
- No extra inputs, loops, buffers or state. Identity early-out when all shadows are off and source is plain. Shadow softness costs 1 tap (softness 0), 5 taps (Pyramid/Pyramid Smoother/Gaussian Low) or 9 taps (Gaussian Medium..Highest) per enabled shadow; noise costs 0, 2 or 6 hashes.
- Clean-room approximations: 4-neighbour gradient edges, gradient-gain cartoon thickness, 12-mode subset, compact 5/9-tap quality kernels, alpha-aware layer-color apply model. Documented with fuel notes in README.md. Omitted shared controls: GPU Rendering, PixelChooser/Mocha, Compare Mode.
