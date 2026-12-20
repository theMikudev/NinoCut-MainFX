---
name: mainfx-bcc-haze
description: mainfx-bcc-haze usage notes for the NinoCut MainFX suite.
---

# BCC+ Haze

Use `com.themikudev.mainfx.bcc_haze` to remove atmospheric haze, restore contrast/clarity and tame excessive blue from UV/blue cast footage.

- `haze` (0..100, default 50): haze-removal amount. Uses a dark-weighted cool blue-white veil inversion `J = (I - veil*A)/(1 - veil)` with `veil = min(0.6, 0.55*haze/100*(1 - 0.5*luma))` and `A = (0.84, 0.92, 1.00)`, then UV-style blue absorption strongest in bright blue-dominant pixels.
- `temperature` (-100..100, default 0): positive (right) cools/blues, negative (left) warms/reddens; `mix_with_original` (0..100, default 0 = full effect, 100 = original). `gpu_rendering` is compatibility-only.
- Presets: `neutral` (haze 0), `light_haze`, `mountain_clear`, `dense_haze`, `blue_sky_tamer`, `cool_clean`, `warm_valley`, `half_mix`.
- Example: `--effect-preset blue_sky_tamer` or `--effect-params '{"haze":65,"temperature":-10,"mix_with_original":25}'`.
- Alpha is preserved; RGB is processed unpremultiplied and re-premultiplied. Haze 0 with Temperature 0, or Mix 100, early-outs untouched. No extra inputs, zero texture taps, zero loops. Clean-room approximation of the documented UV/blue-absorption concept, not pixel-identical to Continuum.
