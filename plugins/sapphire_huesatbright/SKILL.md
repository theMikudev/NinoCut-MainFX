---
name: mainfx-sapphire-huesatbright
description: mainfx-sapphire-huesatbright usage notes for the NinoCut MainFX suite.
---

# HueSatBright

Use `com.themikudev.mainfx.sapphire_huesatbright` for combined hue/saturation/brightness/offset grading (clean-room Sapphire HueSatBright).

- Hue: `hue_shift` in revolutions (-1..1, 1.0 = 360 deg); `preserve_luma` keeps original Rec.709 luma after the hue rotation.
- Color: `saturation` (-2..8; 0 = monochrome, negative inverts chroma), `brightness` (0..8), `scale_colors` (per-channel RGB multiplier, numeric color e.g. [1.05, 1.0, 0.9, 1.0]), `offset_darks` (-8..2; adds offset * clamp(1 - luma, 0, 1) to RGB).
- Mask: optional `--effect-input mask=<image>`; set `mask_enabled` true to use it (off = full effect), pick `mask_use` "Luma" or "Alpha", `blur_mask` px (3-tap separable Gaussian), `invert_mask`.
- Presets: `warm_grade`, `vivid_pop`, `monochrome`, `invert_chroma`, `hue_120_preserve_luma`, `crushed_darks`, `lifted_teal`, `masked_boost` (needs mask_enabled + mask), `masked_invert_alpha` (needs mask_enabled + mask).
- Alpha is preserved; RGB is processed straight and re-premultiplied. Defaults are neutral identity. All float/bool controls except mask_enabled are animatable; hue_shift, saturation, brightness, offset_darks and blur_mask accept keyframes.
