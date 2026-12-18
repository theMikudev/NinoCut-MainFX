---
name: mainfx-bcc-color-balance
description: mainfx-bcc-color-balance usage notes for the NinoCut MainFX suite.
---

# BCC Color Balance

Apply photographic per-channel RGB color balance with three tonal weighting modes.

- Parameters: `type` (`Photo Positive`, `Photo Negative`, `Linear`; default `Photo Positive`), `red_balance` / `green_balance` / `blue_balance` (-100..100%, default 0), and `mix_with_original` (0..100%, default 0 = full effect, 100 = original).
- Positive balance boosts that channel; negative reduces it. Linear applies the same gain at every pixel. Photo Positive weights brighter channel values more and leaves 0 unchanged. Photo Negative weights darker channel values more and leaves 1 unchanged.
- Closed-form formula: gain `g = 2^(balance/100)`, weight `w = 1` (Linear), `w = c` (Photo Positive), or `w = 1 - c` (Photo Negative); filtered `f = clamp(c * (1 + (g - 1) * w), 0, 1)`; blend `mix(f, c, mix_with_original/100)`. Alpha is preserved and RGB is re-premultiplied.
- Presets: `warm_positive`, `cool_shadows`, `linear_warm`, `portrait_balance`, `tungsten_fix`, `half_mix_positive`.
- Example: `--effect-preset warm_positive` or `--effect-params '{"type":"Photo Negative","red_balance":-15,"blue_balance":22,"mix_with_original":25}'`.
- No extra image/map/matte inputs; deterministic, single-pass, zero texture taps. Neutral defaults (all balances 0) leave the image unchanged.
