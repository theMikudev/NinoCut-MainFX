---
name: mainfx-bcc-vector-blur-dissolve
description: mainfx-bcc-vector-blur-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Vector Blur Dissolve

Clean-room BCC+ Vector Blur Dissolve transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_vector_blur_dissolve`. Two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming/revealed clip; optional `--effect-input map=<image>` supplies an external vector map. Output `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact 0/1 early-outs). Animate 0 -> 100.
- **Vector Blur Group:** `vector_type` Value (Value / Gradient); `blur_length` 40 (0..200 px); `angular_offset` 0 (-360..360 deg); `bias` 0 (-100..100 %); `falloff` 50 (0..100 %); `cycles` 1 (0.1..8); `gradient_flattening` 0 (0..100 %); `edge_mode` Repeat (Transparent / Repeat / Reflect / Wrap); `vector_map` Transition Image (Transition Image / External Map); `channel` Luminance (Red / Green / Blue / Alpha / Luminance / Hue / Saturation); `map_softness` 0 (0..20 px).
- **Prism Group:** `prism_enable` true; `short_color` #3366ff; `mid_color` #33cc66; `long_color` #ff4433; `vector_map_layer` Blur Source (Blur Source / Source Layer / Reveal Layer); `apply_blur_to` Dissolve (Dissolve / Outgoing / Incoming / Incoming and Outgoing / Off); `reverse_blur_on_reveal` false.
- **Color Correct Group:** `hue` 0 (-180..180 deg); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red`/`green`/`blue` 100 (0..400 %).
- **Animation Tuning Group:** `ease_in` 20 (0..100 %); `ease_mid` 20 (0..100 %); `ease_out` 20 (0..100 %).

## Presets

`classic_vector`, `motion_streak`, `gradient_flow`, `outgoing_smear`, `incoming_mirror`, `chromatic_dissolve`.

## Notes

- Taps / fuel: single shader, no passes; 5-tap triangular streak kernel (40 nearest reads/pixel when both layers blurred, 20 for one layer) + 1..9 vector-map samples (up to 8 reads each for Blur Source, 4 for single layer/external); worst case <= 112 nearest reads/pixel; endpoints, Off and zero-length paths are far cheaper.
- Approximations: defaults/ranges/vector formulas/5-tap kernel/prism distance tint are clean-room choices; Blur Source = source/to mix at raw progress; External Map falls back to transition image when missing; Reverse Blur on Reveal applies to Incoming/Incoming-and-Outgoing only; host-only OSC Enable and GPU Rendering omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_vector_blur_dissolve --effect-preset classic_vector --effect-params '{"completion":50}' --effect-input to=shot2.png`.
