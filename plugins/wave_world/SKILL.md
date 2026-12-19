---
name: mainfx-wave-world
description: Stateful Wave World liquid simulation effect (height map / wireframe preview) usage notes for the NinoCut MainFX suite.
---

# Wave World

Use `com.themikudev.mainfx.wave_world` to generate animated grayscale wave height maps (for displacement, Caustics, Colorama/Input Phase, or track mattes) or a 3D wireframe preview of a liquid surface simulated on a persistent grid.

## Key controls

- `view`: "Height Map" (default, grayscale displacement map) or "Wireframe Preview" (white water grid, green ground grid, cyan white-level and violet black-level rectangles; rotation/scale only affect this view).
- `pre_roll` (seconds, default 0): simulates waves before frame 0. With 0 the first frame is a flat still surface; use 1.5-2.2 s with the Ring/Line producers for visible ripples at frame 0.
- `height` (water level above black ground, default 0.5) and `steepness` (ground elevation = ground luma * steepness, default 0.5): raise steepness above `height / groundLuma` to create dry areas. Animating `steepness`/`height` between sequential frames produces pulses scaled by `wave_strength`.
- `ground_layer`: "Source Layer" uses the source layer's luma as elevation; "Ground Input" uses `--effect-input ground=map.png` (only the first frame is sampled).
- Producers 1/2: `prodN_type` Ring or Line, `prodN_position` [0..1], `prodN_height_length`, `prodN_width`, `prodN_angle`, `prodN_amplitude` (0 disables), `prodN_frequency` (Hz), `prodN_phase` (0 = convex first, 180 = concave first).
- Output tone: `brightness`, `contrast`, `gamma_adjustment` (Height Map only), `render_dry_areas_as` (Same as Water / Transparent / Black / White), `transparency` (alpha reduction in shallows).
- Grid: `grid_res_x`/`grid_res_y` default 40, max 60; `grid_res_downsamples` only lowers effective resolution when the short side is below 64 px.

## Presets and tips

- `calm_rings` (Ring ripples, pre-roll 1.8 s), `line_swell` (crossing Line producers with gamma 1.3), `shallow_shore` (transparent shallows and dry areas), `pulsing_ground` (pair with animated `steepness` keyframes and `wave_strength` ~1.5), `wireframe_preview`, `dense_60` (60x60 grid).
- Render sequences (`--frames 0:N`) rather than isolated frames so the persistent state advances one simulation step per frame; single-frame renders start fresh at pre-roll.
- Keep Height Map peaks inside 0..1 using Brightness/Contrast to avoid clipping for displacement maps.
- Use `wave_strength` 0.5-2.0 with animated `steepness` 0.45->0.9 for pulsing water; static steepness produces no ground-animation waves.
- State is 114752 bytes per instance (8 state arrays, max 60x60 padded grid, 240 pre-roll/catch-up step cap).
