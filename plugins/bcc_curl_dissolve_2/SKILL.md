---
name: mainfx-bcc-curl-dissolve-2
description: mainfx-bcc-curl-dissolve-2 usage notes for the NinoCut MainFX suite.
---

# BCC Curl Dissolve 2

Use `com.themikudev.mainfx.bcc_curl_dissolve_2` for a clean-room, original second-generation curl dissolve transition: a divergence-free fbm curl-noise warp with optional tangential twist is gated by a Circle or angled Line region sweep, adds a brightness/contrast glow peak, and blends the outgoing source into the incoming `to` image over a cross-dissolve. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both early-out and bypass warp/glow/dissolve).
- Region Animation Group: `animation_type` None | Out | In | Out & In | In & Out (default None); `region_type` Circle | Line (default Circle); `direction` -360..360 deg (default 0; Line only); `softness` 0..100% (default 30); `center_point` vec2 [0.5, 0.5].
- Curl Group: `curl_amount` 0..200 px peak displacement (default 45); `curl_scale` 0.25..4 x frequency (default 1; cell = min(w,h)/(4*scale)); `curl_speed` 0..5 x drift (default 1); `twist` 0..180 deg (default 60; 0 = pure curl noise, 180 = full tangential swirl blend); `flow_angle` -360..360 deg drift direction (default 0); `random_seed` int 0..9999 (default 1); `edge_mode` Clamp | Transparent | Repeat | Reflect (default Clamp).
- Color Group: `brightness_peak` 0..200% (default 35); `contrast_peak` 0..200% (default 45) — applied at the feathered region front (gate 4m(1-m)) or whole image for None, scaled by the envelope.
- Animation Tuning Group: `glow_ease_in`, `glow_ease_mid`, `glow_ease_out` 0..100% (default 0; mid raises the envelope exponent `(4u(1-u))^(1+mid)`); `dissolve_duration` 0..100% (default 100; smaller concentrates the dissolve in the middle).

## Presets
`circle_out_curl`, `line_in_twist`, `out_and_in_soft`, `in_and_out_fast`, `global_curl`, `transparent_warp`, `full`.

## Notes
- Single pass, no loops, nearest sampling only. Active path: 4 fbm2 potential samples (2 octaves each) plus 8 nearest reads per pixel; glow adds arithmetic only. 0/100 completion skip everything.
- Clean-room scope: "BCC Curl Dissolve 2" has no dedicated public control list in the researched Continuum 2027 notes. This plugin uses the documented classic BCC Curl Dissolve region/color/easing controls as a skeleton and adds original curl-noise controls; formulas and defaults are MainFX choices, not a vendor replica. The region sweep gates curl/glow, not a hard wipe. Details are in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_curl_dissolve_2 --effect-preset circle_out_curl --effect-params '{"completion":50}' --effect-input to=shot2.png`.
