---
name: mainfx-sapphire_softfocus
description: mainfx-sapphire_softfocus usage notes for the NinoCut MainFX suite.
---

# SoftFocus

Use `com.themikudev.mainfx.sapphire_softfocus` (SoftFocus) to combine a blurred copy of the source with the original for soft-focus, bloom or dreamy looks.

- Blur: `soft_width` 0..2 (default 0.224, kernel radius = soft_width*0.5*min(w,h) px), `width_rel` vec2 [1,1] (0..8 per axis; X for horizontal, Y for vertical radius).
- Mix: `mix_with_blurred` 0..1 (0 = 50/50 source/blur, 1 = blur only); `mix_with_source` 0..1 (adds original back). `brightness` 0..4 (1), `offset_darks` -8..2 (0, negative adds contrast).
- Output: `opacity` = All Opaque | Normal (default) | As Premult. `subpixel` and `show_soft_width` are parity-only toggles.
- Optional `mask` input (--effect-input mask=<image>): only mask-weighted taps contribute to the blur and the result is mixed by the pixel mask; `mask_use` = Luma (default) | Alpha, `invert_mask`; `blur_mask` is parity-only (mask unsmoothed).
- Presets: default_soft_focus, subtle_soften, dreamy_glow, portrait_bloom, anamorphic_soft, vertical_soft, strong_blur, contrast_darks.
- Limits: single shader, fixed 9-tap Gaussian-ring kernel (0.25 center, 0.125 axial, 0.0625 diagonal), nearest clamp sampling, 9 source taps always + 9 mask taps only when mask connected. Clean-room approximations: Gaussian replaced by 9-tap ring quadrature (visible discrete taps at large widths), parity-only subpixel/blur_mask/show toggle.
