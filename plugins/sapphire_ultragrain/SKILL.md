---
name: mainfx-sapphire-ultragrain
description: mainfx-sapphire-ultragrain usage notes for the NinoCut MainFX suite.
---

# UltraGrain

Clean-room Sapphire 2027 UltraGrain remake (`S_UltraGrain`): simulated digital-camera grain with per-channel amplitudes, tone-dependent grain (darks/mids/brights and midtone positions per RGB channel), grain size/blur, Grain Mono, Grain Seed and an optional mask input.

Recommended settings:
- Start with `--effect-preset documented_defaults` for the documented Sapphire look, `low_light_fine` for fine dark-weighted grain, `heavy_8mm` for coarse strong grain, or `mono_clean` for equal-channel monochrome grain.
- Grain Amp 0.6-1.4 is a practical range; Grain Amp 0 is an identity early-out. Grain Size 0.8-2.5 changes coarseness (cell = max(0.2, 1.15 / Grain Size) px). Grain Blur 0.01-0.05 plus Grain Blur Red/Green/Blue softens the grain.
- Grain Amp Darks/Mids/Brights with Midtone Pos Red/Green/Blue shape where grain lives: raise Darks for shadow grain, lower Brights to protect highlights.
- Grain Mono shares one pattern across RGB; set Amp RGB, Midtone Pos RGB and Blur RGB equal for true monochrome. Grain Seed is deterministic; the pattern changes every frame.
- Mask blend: set `use_mask` true and pass `--effect-input mask=<png>` (white = grain result, black = source); `mask_use` Luma/Alpha, `blur_mask`, `invert_mask`.
- Output is premultiplied RGBA8, same dimensions. The noise synthesis is a clean-room hash/value-noise approximation, not a bit-exact clone of Sapphire's generator.
