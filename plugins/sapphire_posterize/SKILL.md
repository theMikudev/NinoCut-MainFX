---
name: mainfx-sapphire-posterize
description: mainfx-sapphire-posterize usage notes for the NinoCut MainFX suite.
---

# Posterize

Use `com.themikudev.mainfx.sapphire_posterize` (catalog `fx-sapphire-posterize`) for a clean-room Sapphire 2027 Posterize: reduces colors into solid posterized regions.

- Defaults: Amount 0.1, Preserve Chroma 1, Smooth Edges 0.1, Smooth Source 0.008, Color Phase 0, Phase Red/Green/Blue 0, Scale Lights 1, Offset Darks 0, Saturation 1, Opacity Normal, use_mask off, Mask Use Luma, Blur Mask 0.05, Invert Mask off.
- Levels: `N = max(2, round(mix(32, 2, Amount)))`. Quantizer: `x = v*(N-1) + phase`, `q = (floor(x) + softstep(fract(x), SmoothEdges)) / (N-1)`, then `mix(q, v, SmoothEdges)` (Smooth Edges 1 = no posterize).
- Preserve Chroma 1: quantize Rec.709 luma only, keep chroma additively (`rgb + (Yq - Y)`); 0: quantize R/G/B with ColorPhase + PhaseRed/Green/Blue; intermediate values interpolate.
- Smooth Source pre-blurs the input: fixed 5-tap separable Gaussian, sigma = Smooth Source * 0.5 * min(width, height) px.
- Grade after posterize: Scale Lights, Offset Darks (adds weight * (1 - luma)), Saturation around Rec.709 luma.
- Mask: add `--effect-input mask=<png>` and set `use_mask: true`; white = posterized result, black = source; Luma/Alpha, Blur Mask (5-tap), Invert Mask.
- Presets: `classic_posterize`, `comic_poster`, `rgb_poster`, `eighties_pop`, `soft_steps`, `mono_poster`, `masked_poster` (needs mask input).
- Output: premultiplied RGBA8, same dimensions; no loops in the final shader; clean-room level mapping and soft quantizer.
- Verified fuel (NinoCut 1.8.0): all default + 7 presets pass at 64x64; default also at 80x80/96x54; default exhausts fuel at 128x72 (budget 200M + 1024/px).
