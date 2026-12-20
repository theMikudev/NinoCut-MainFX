---
name: mainfx-bcc-curl-dissolve
description: mainfx-bcc-curl-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Curl Dissolve

Use `com.themikudev.mainfx.bcc_curl_dissolve` for a clean-room BCC+ Curl Dissolve transition: animated organic Curl/Swirl/Ripple warp regions carry the source into `to`, with surface light, optional chromatic separation, edge modes, color correction and ease. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass the whole effect).
- Curl: `warp_type` Curl | Swirl | Ripple (default Curl); `density` int 1..32 (default 8); `warp_amplitude` 0..300 px (default 45); `warp_amplitude_randomizer` 0..100% (default 30); `warp_direction_randomizer` 0..100% (default 30); `radius` 1..100% (default 18, percent of half shorter side); `radius_randomizer` 0..100% (default 30); `flow_direction` Right | Left | Up | Down (default Right); `flow_direction_randomizer` 0..100% (default 25); `flow_speed` 0..10 x (default 1); `flow_speed_randomizer` 0..100% (default 25); `random_seed` int 0..9999 (default 1).
- Bulge / Spherize Light: `light_level` 0..200% (default 50); `light_direction` -180..180 deg (default -45); `light_elevation` 0..90 deg (default 35); `light_width` 0..100% (default 40); `light_color` #ffffff; `shade_level` 0..100% (default 30); `shade_color` #101018; `specular_level` 0..200% (default 35); `specular_color` #ffffff.
- Chromatic Separation: `chromatic_separation` bool (default false); `spread` 0..100% (default 25); `bias` -100..100% (default 0); `spectral_blend` 0..100% (default 50); `samples` int 1..8 (default 3); `red_amount`, `green_amount`, `blue_amount` 0..100% (default 100); `alpha_amount` 0..100% (default 0).
- Advanced: `edge_mode` Clamp | Transparent | Repeat | Reflect | Wrap (default Clamp); `apply_curl_to` Dissolve | Source | To (default Dissolve).
- Color Correct Group (neutral defaults, active transition only): `hue` -180..180, `saturation` 0..400, `brightness` -100..100, `contrast` 0..400, `gamma` 0.1..4, `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400.
- Animation Tuning: `ease_in`, `ease_mid`, `ease_out` 0..100% (default 0).

## Presets
`liquid_curl`, `tiny_swirl_down`, `chromatic_curl`, `soft_ripple`, `transparent_source`, `full`.

## Notes
- Single pass, no extra passes, nearest sampling only. Active path always runs a fixed 3x3 cell region search (18 `hash2` calls). Non-chromatic path: 4 nearest RGBA taps. Chromatic path: up to `Samples` (max 8) spectral samples x 8 nearest channel taps, so prefer Samples <= 4 with Chromatic Separation on large frames. Early-outs at 0/100 skip everything.
- Clean-room approximations: region field, randomizer derivation, warp gains/fallout, radial chromatic model, light/shade/specular equations, Color Correct constants and ease curves are original MainFX choices; Warp Type options and sampling selects are clean-room. Fine details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_curl_dissolve --effect-preset chromatic_curl --effect-params '{"completion":50}' --effect-input to=shot2.png`.
