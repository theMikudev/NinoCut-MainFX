---
name: mainfx-bcc-texture-wipe
description: mainfx-bcc-texture-wipe usage notes for the NinoCut MainFX suite.
---

# BCC+ Texture Wipe

Clean-room BCC+ Texture Wipe transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_texture_wipe`. Two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming/revealed clip; optional `--effect-input texture=<image>` supplies a custom wipe map. Output `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs (View Matte never overrides endpoints).

## Key parameters

- `completion` 0..100 (default 0; exact 0/1 early-outs). Animate 0 -> 100.
- **Matte group:** `view_matte` false (preview processed matte as opaque grayscale at intermediate progress); `texture_map` Procedural (Procedural / Texture Input; missing texture input falls back to Procedural); `channel` Luma (Luma / Red Channel / Green Channel / Blue Channel / Alpha Channel); `pre_smoothing_amount` 0 (0..20 px, 5-tap cross); `softness` 50 (0..100 %; 100 disables Choke, 0 gives near-binary extract and hard edge); `choke` 0 (-100..100 %; positive expands opaque regions, scaled by 1 - softness); `blur` 8 (0..100 %, post 5-tap cross matte blur).
- **Color Correct Group:** `hue` 0 (-180..180 deg); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red`/`green`/`blue` 100 (0..400 %).
- **Animation Tuning Group:** `ease_in` 20 (0..100 %); `ease_out` 20 (0..100 %).

## Presets

`procedural_clouds`, `soft_organic`, `hard_choke`, `channel_red`, `alpha_matte`, `input_texture`.

## Notes

- Taps / fuel: 2 stages (tw_matte pass + final shader), no loops; pre-smoothing 1 or 5 map taps; post blur 1 or 5 pass reads; composite 2 nearest layer samples per channel; endpoints bypass all real work. Procedural map uses deterministic 3-octave value noise.
- Approximations: defaults/ranges/procedural noise/Softness-Choke equations/threshold sweep are clean-room choices; Texture Map is modeled as Procedural vs optional Texture Input; host-only OSC Enable, View Ease Curve and GPU Rendering omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_texture_wipe --effect-preset input_texture --effect-params '{"completion":50}' --effect-input to=shot2.png --effect-input texture=map.png`.
