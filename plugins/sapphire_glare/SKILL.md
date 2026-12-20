---
name: mainfx-sapphire-glare
description: mainfx-sapphire-glare usage notes for the NinoCut MainFX suite.
---

# Glare

Clean-room Sapphire 2027 Glare remake (`S_Glare`): composites rainbow halos and glint-like rays on bright source areas. Optional inputs: `background` (image combined with the glares) and `matte` (scales source highlight colors/brightness before glares are generated).

Recommended settings:
- Start with `--effect-preset documented_defaults` (Classic Halo, threshold 0.8, size 0.8). Stylized presets: `star_burst`, `anamorphic_blue`, `cross_flare`, `ring_halo`, `wide_burst`, `rainbow_chromatic`, `convolve_soft`, `alpha_glare`.
- Threshold 0.6-0.9 restricts glares to bright spots; lower values produce glares from more areas. Threshold Add Color raises the threshold on a chosen color; Threshold Blur (0..1) softens highlights via ramp widening + 5-tap cross blur.
- Size 0.5-2.0 controls glare radius (base radius = min(w,h) * (0.02 + 0.07 * Size) px); Rel Height makes glares elliptical; Rotate rotates rays; Rays Length / Rays Thickness / Rays Num Scale shape rays (num scale below 0.25 = horizontal only, below 0.75 = horizontal+vertical, otherwise 4 axes; values above 1 boost ray gain).
- Grade with Scale Colors, Saturation (-2..8) and Hue Shift (-1..1 revolutions); Brightness 0 disables the gather. Style `Soft Chromatic` adds rainbow radial fringes.
- Convolve on gives screen-like blending; Glare Under Source puts glares beneath the source layer; Source Opacity and Background + Bg Brightness control base compositing. Glare From Alpha 1 builds gray glares from alpha; Affect Alpha adds glare opacity to output alpha.
- Matte: `--effect-input matte=<png>` with Matte Type Luma/Color/Alpha and Invert Matte. Background: `--effect-input background=<png>`. Output is premultiplied RGBA8, same dimensions; Glare Res Half/Quarter widen cross blur instead of downsampling, and rays are single-distance gathers around highlights (clean-room approximation).
