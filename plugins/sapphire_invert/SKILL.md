---
name: mainfx-sapphire-invert
description: mainfx-sapphire-invert usage notes for the NinoCut MainFX suite.
---

# Invert

Use `com.themikudev.mainfx.sapphire_invert` (Sapphire Invert, clean-room remake) to reverse colors and optionally invert luma, chroma, RGB channels and alpha, then apply basic color correction and optional mask matte.

- **Invert toggles:** `invert_luma` (default on, `Y -> 1-Y`) and `invert_chroma` (default on, chroma negated); both on gives an exact RGB negative. `invert_red` / `invert_green` / `invert_blue` (default off) toggle the named channel after luma/chroma inversion, so with both defaults on they un-invert that channel. `invert_alpha` (default off) sets output alpha to `1 - alpha`.
- **Remult By Alpha:** `remult_by_alpha` (default off) adds an extra alpha scale to straight RGB on semi-transparent pixels (effective premultiplied RGB `c*alpha^2`); no effect at alpha 1.
- **Color correction:** `scale_lights` (0..16, default 1), `tint_lights` (color, default `#ffffff`), `tint_darks` (color, default `#000000`, weighted by darkness `1 - clampedLuma`), `offset_darks` (-8..2, default 0, also weighted by darkness), `saturation` (-2..8, default 1, applied to chroma before tints; 0 leaves only gray plus tint colors).
- **Mask:** optional extra input `mask` (role matte, default off). Enable `use_mask` (NinoCut gate, default false because unbound optional inputs sample as 0), choose `mask_use` `Luma` or `Alpha`, optional `blur_mask` (Gaussian sigma px, default 0.05, cap 16) and `invert_mask`. White mask areas use the effect result, black areas keep the source; pass `--effect-input mask=<image>` (same size as source). `use_mask` off applies the effect everywhere.
- **Output:** premultiplied RGBA8, same dimensions. Defaults produce a full RGB negative; alpha is unchanged unless Invert Alpha is on.

Presets: `classic_negative`, `chroma_only`, `luma_only`, `uninvert_red`, `negative_film`, `warm_tint_mono`, `boosted_negative`, `alpha_invert_remult`, `masked_warm_negative`, `masked_alpha_holdout`. The two `masked_*` presets need `--effect-input mask=<image>`. Internal formulas are clean-room choices; see README for the exact math and caps.
