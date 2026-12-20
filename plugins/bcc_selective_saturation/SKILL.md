---
name: mainfx-bcc-selective-saturation
description: mainfx-bcc-selective-saturation usage notes for the NinoCut MainFX suite.
---

# BCC+ Selective Saturation

Independently adjusts saturation in the shadows, midtones and highlights.

- Parameters: `view` (`Output`, `Shadows`, `Midtones`, `Highlights`; default `Output`); per-band `shadows_saturation` / `midtones_saturation` / `highlights_saturation` (-100..100%, default 0), `*_position` (0..100%, defaults 0 / 50 / 100) and `*_range` (0..100%, default 50); `mix_with_original` (0..100%, default 0 = filtered, 100 = original); `gpu_rendering` compatibility enum.
- Tonal weights use Rec.709 luminance `Y` of straight RGB: `w = 1 - smoothstep(0, max(range/200, 0.0001), |Y - position/100|)`. Each band is a smooth triangle centred on Position; Range 50 gives half-width 0.25 luma.
- Clean-room saturation model: `gain = clamp(1 + ws*ss/100 + wm*sm/100 + wh*sh/100, 0, 4)`; filtered `f = clamp(Y + (c - Y) * gain, 0, 1)` per RGB channel. Saturations add where bands overlap; with the default non-overlapping positions (0/50/100, range 50) the weights sum to 1. Positive saturates, negative desaturates.
- Diagnostic views `Shadows`, `Midtones`, `Highlights` output the corresponding band weight as greyscale (premultiplied by source alpha). `gpu_rendering` is compatibility-only and never changes output.
- Presets: `neutral`, `vivid_midtones`, `rich_shadows`, `soft_highlights`, `muted_shadows_pop_mids`, `bleached_highlights`, `cinematic_split`, `pastel`, `shadows_view`.
- Example: `--effect-preset muted_shadows_pop_mids` or `--effect-params '{"midtones_saturation":30,"highlights_saturation":-35,"mix_with_original":20}'`.
- Zero texture taps, no loops/buffers/inputs, deterministic single-pass RGBA8. Early-outs: Output view with all saturations 0 or Mix with Original 100 passes the source straight through. Neutral defaults are an exact identity. Alpha is preserved; RGB is processed straight, then re-premultiplied.
