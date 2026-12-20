---
name: mainfx-bcc-multitone-mix
description: mainfx-bcc-multitone-mix usage notes for the NinoCut MainFX suite.
---

# BCC MultiTone Mix

Maps one source channel through up to five color stops.

- Stops: Black (level 0) -> Black Color; Source 1 at `source1_level`; Midpoint at `midpoint_level`; Source 3 at `source3_level`; White (level 1 = 255) -> White Color. Levels are 0..255 (defaults 64/128/192) and runtime-clamped non-decreasing (`l1 <= l2 <= l3`).
- Each of `black_source`, `source1_source`, `midpoint_source`, `source3_source`, `white_source` accepts `Color`, `Layer 1`, `Layer 2`; intermediate stops also accept `Off`, which removes that stop and linearly bridges across it. Layer stops read straight RGB from optional inputs via `--effect-input layer1=...` / `layer2=...` (missing input reads black).
- `input_channel`: `Luma` (Rec.709), `Red`, `Green`, `Blue`, and `* Inverse` variants (`v = 1 - channel`). `output_channels`: `RGB`, single channels, pairs, or `Difference` (`|mapped - source|`); unprocessed channels keep the source. `mix_with_original` 0..100% blends back to source (default 0).
- Formula: find nearest active stop <= v (forward scan) and nearest active stop > v (reverse scan), then `t = clamp((v - loLevel)/(hiLevel - loLevel), 0, 1)`, `mapped = mix(loColor, hiColor, t)`; clamp and mix with source.
- Presets: `steel_gold_default`, `neutral_bw`, `teal_orange`, `sepia_five`, `neon_night`, `cyanotype`, `layer_blend`, `red_channel_difference`.
- Example: `--effect-preset teal_orange` or `--effect-params '{"input_channel":"Green Inverse","source1_source":"Off","output_channels":"Difference","mix_with_original":25}'`.
- Zero image taps for Color/Off stops; at most 8 one-pixel taps when optional layers are sampled. No passes/buffers/loops; per-pixel arithmetic is constant. Early-outs: transparent pixels and Mix with Original 100 return the source. Alpha is preserved; RGB is straight during mapping and re-premultiplied.
