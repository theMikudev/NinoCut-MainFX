---
name: mainfx-sapphire-tint
description: mainfx-sapphire-tint usage notes for the NinoCut MainFX suite.
---

# Tint

Use `com.themikudev.mainfx.sapphire_tint` (clean-room Sapphire 2027 S_Tint remake) to split-tone an image: `tint_lights` (default #ffffff) tints brighter regions by multiplication weighted to lights, `tint_darks` (default #000000) adds color to darker regions weighted to shadows, `source_saturation` (default 1, -2..8; 0 keeps only tint colors) scales chroma around Rec.709 luma, `scale_lights` (default 1, 0..10) scales before the light tint, and `offset_darks` (default 0, -8..2) adds a gray value to shadows.

- Formula on straight source RGB S: Y=luma(S); C=clamp(Y+sat*(S-Y),0,1); L=luma(C); wl=L; wd=1-L; T=clamp((C+(tint_darks+offset_darks)*wd)*scale_lights*mix(1,tint_lights,wl),0,1). Defaults are identity.
- Matte input is REQUIRED: pass `--effect-input matte=<layer-sized image>`; white areas show the tinted result, black areas show the source. To emulate Sapphire's Mask=None pass an opaque white image. `mask_use` is Luma (default, Rec.709 of the supplied matte RGB channels) or Alpha; `invert_mask` flips the mask; `blur_mask` is Gaussian sigma in pixels (default 0.05, capped 0..8, bypassed <=0.05) using a 5-tap separable Gaussian.
- Alpha is preserved unchanged; RGB is processed straight and re-premultiplied. Output is premultiplied RGBA8, same dimensions. No OCIO/Mocha/motion blur; see README for clean-room approximations.
- Presets: `cinematic_teal_orange`, `sepia`, `moonlight`, `vibrant_duotone`, `faded_film`, `crisp_contrast`.
