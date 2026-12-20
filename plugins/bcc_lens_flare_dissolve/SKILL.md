---
name: mainfx-bcc-lens-flare-dissolve
description: mainfx-bcc-lens-flare-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Lens Flare Dissolve

Clean-room remake of BCC Lens Flare Dissolve (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_lens_flare_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming/reveal clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **completion** - Transition Completion 0..100% (default 0); animate it from 0 to 100 to run the transition.
- **Flare Group:** `light_source` [0.3, 0.35] (XY vector); `pivot` [0.5, 0.5] (XY vector); `flare_on` true (true / false); `flare_color` #fff2d0 (color); `flare_intensity` 100 (0..400 percent); `flare_scale` 1 (0.1..4 x); `flare_position` 100 (-200..200 percent); `blend` Add (Add / Screen); `draw_ring` false (true / false); `ring_color` #7fc8ff (color); `ring_intensity` 60 (0..400 percent); `ring_radius` 35 (0..200 percent)
- **Light Flicker Group:** `flicker_type` Smooth (Smooth / Sharp); `flicker_speed` 2 (0..20 x); `flicker_amount` 15 (0..100 percent)
- **Auo-Shimmer Group:** `shimmer_speed` 2 (0..20 x); `shimmer_amount` 20 (0..100 percent)
- **Rays Group:** `rays_on` true (true / false); `rays_shape` Star (Star / Burst / Cross / Anamorphic); `rays_color` #ffe0a8 (color); `rays_mix_with_flare` 50 (0..100 percent); `rays_intensity` 80 (0..400 percent); `rays_scale` 1 (0.1..4 x); `rays_position` 0 (-100..100 percent); `rays_rotation` 0 (-180..180 degrees); `rays_type` Straight (Straight / Taper / Bright Taper); `rays_width` 1 (0.2..8 x); `rays_count` 12 (3..32); `sub_beam_on` false (true / false); `sub_beam_count` 3 (2..8); `rays_scale_variance` 40 (0..100 percent); `rays_seed` 0 (0..9999)
- **Fog Group:** `fog_on` false (true / false); `fog_intensity` 35 (0..200 percent); `fog_color` #ffffff (color); `fog_mix_with_flare` 50 (0..100 percent); `fog_scale` 1 (0.2..4 x); `fog_rotation` 0 (-180..180 degrees)
- **Polygons Group:** `polygons_on` false (true / false); `polygon_color` #ffb86b (color); `polygon_intensity` 50 (0..200 percent); `polygon_scale` 1 (0.1..4 x); `polygon_position` 50 (-200..200 percent); `polygon_rotation` 0 (-180..180 degrees); `polygon_count` 3 (0..12); `polygon_shape` Hexagon (Pentagon / Hexagon); `polygon_spread` 20 (0..100 percent)
- **Discs Group:** `discs_on` false (true / false); `disc_color` #8ecbff (color); `discs_intensity` 45 (0..200 percent); `discs_scale` 1 (0.1..4 x); `discs_position` 40 (-200..200 percent); `discs_count` 4 (0..12); `discs_spread` 16 (0..100 percent)
- **Hollows Group:** `hollows_on` false (true / false); `hollow_color` #ffd7f0 (color); `hollows_intensity` 40 (0..200 percent); `hollows_scale` 1 (0.1..4 x); `hollows_position` 30 (-200..200 percent); `hollows_count` 3 (0..12); `hollows_spread` 15 (0..100 percent)
- **Element Variation:** `element_variance` 35 (0..100 percent); `element_seed` 7 (0..9999)
- **Stripe Group:** `stripe_on` false (true / false); `stripe_color` #ffd9a0 (color); `stripe_intensity` 45 (0..200 percent); `stripe_length` 75 (0..200 percent); `stripe_position` 0 (-100..100 percent); `stripe_angle` 0 (-180..180 degrees); `stripe_softness` 35 (0..100 percent)
- **Color Group:** `brightness_peak` 110 (0..200 percent); `contrast_peak` 110 (0..200 percent); `saturation_peak` 105 (0..200 percent); `mix_with_original` 0 (0..100 percent)
- **The Animation Tuning Group:** `flare_ease_in` 0 (0..100 percent); `flare_ease_mid` 0 (0..100 percent); `flare_ease_out` 0 (0..100 percent); `dissolve_duration` 100 (0..100 percent)

## Presets

Seven presets (`classic_warm`, `anamorphic_blue`, `ghost_hexagons`, `fog_burst`, `hollow_orbit`, `full_flare_mix`, `full`) cover warm ring/star, blue anamorphic streak, axis ghosts, fog burst, hollow orbit, a full multi-element showcase and exact 100%.

## Clean-room notes

- The official BCC Lens Flare Dissolve page lists 257 controls across 21 groups with no defaults, ranges, formulas or presets. A one-pass real-time plugin cannot reproduce all optical elements 1:1. This clean-room version selects 79 representative controls: core/ring Flare, Light Flicker, Auto-Shimmer, analytic Rays, Fog, Polygons, Discs, Hollows, Stripe, Color peaks and Animation Tuning.
- `element_variance` and `element_seed` (group Element Variation) are clean-room consolidated stand-ins for the many per-group scale/intensity/color variance and seed sliders; `blend` (Add/Screen) is a clean-room convenience based on the BCC+ flare family. `light_source`, `pivot`, axis placement and all defaults/ranges are original clean-room choices.
- Rays are analytic cosine lobes rather than pre-rendered textures; Shapes Star/Burst/Cross/Anamorphic and types Straight/Taper/Bright Taper are clean-room formulas, and `rays_shape` Anamorphic intentionally adds an extra rotated bar plus partial stellar rays. Ghosts are flat 2D shapes with hash variation, not 3D-projected lens elements. Fog is 3-octave direct FBM with an anisotropic envelope, not volumetric scattering. Stripe is a Gaussian bar, not a diffraction profile.

## Fuel notes

Single pass, no render buffers, no texture taps beyond the local source/`to` pixels (implicit source read + 1 nearest `to` read per channel in the active path). Work is dominated by trigonometry and up to 3 bounded loops: Polygons, Discs and Hollows each clamp count to 12 -> at most 36 ghost evaluations per pixel; each enabled group is additionally gated by its toggle, count > 0 and intensity > 0. Fog adds one 3-octave `fbm2` when enabled. No loops run for disabled/zero-count groups and endpoints skip everything. Heavy all-groups presets are still bounded and deterministic.

See README.md for the full behavior formulas, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_lens_flare_dissolve --effect-preset classic_warm --effect-params '{"completion":50}' --effect-input to=shot2.png`.
