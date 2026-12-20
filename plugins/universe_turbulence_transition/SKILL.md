---
name: mainfx-universe-turbulence-transition
description: mainfx-universe-turbulence-transition usage notes for the NinoCut MainFX suite.
---

# Turbulence Transition

Clean-room remake of Universe — Turbulence Transition (Transitions effect). Effect id `com.themikudev.mainfx.universe_turbulence_transition`.

## Key parameters
- Getting Started: `mix` 0..100 % (default 0; animate 0 -> 100; 0/100 exact passthroughs). Required image input `to` = clip B (`--effect-input to=img`).
- Modify the Transition: `pattern` (Clouds/Billowed/Ridged/Plasma), `transition_type` (Dissolve, Top Left/Middle/Right, Left Edge, Right Edge, Bottom Left/Middle/Right), `animation` (Linear Tween/Ease In/Ease Out/Ease In Out/Exponential/Hold; default Linear Tween), `noise_speed` 0..400, `noise_detail` 0..10 (default 1), `noise_complexity` 1..5 (default 3), `noise_seed` 0..99999.

## Presets
`cloud_dissolve`, `billowed_ease`, `ridged_left_wipe`, `plasma_storm`, `corner_reveal`, `fine_chaos`.

## Notes
- Clean-room from the public help-page description only. Documented facts used: 4 patterns, 9 transition types, Noise Speed max 400, Noise Detail 0..10 with default 1, Noise Complexity 1..5, Mix 0..100, Linear Tween default. Undocumented items are clean-room choices: the easing option names other than Linear Tween, Noise Speed default (100) and seed range (0..99999), the specific fBm basis and pattern formulas, the 60/40 directional bias and the 0.05 soft boundary. The vendor's presets are unpublished; the six presets here are clean-room.
- Sampling is nearest-neighbour with clamped borders; premultiplied RGBA8 is mixed per channel.
- Fuel: one 3D fBm evaluation per pixel (octaves = Noise Complexity) plus at most 2 clip samples; HD frames are near the default fuel budget at complexity 5, lower complexity or resolution is cheaper.
