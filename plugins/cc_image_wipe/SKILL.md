---
name: mainfx-cc-image-wipe
description: mainfx-cc-image-wipe usage notes for the NinoCut MainFX suite.
---

# CC Image Wipe

Use `com.themikudev.mainfx.cc_image_wipe` to wipe with an image matte: pass `--effect-input to=shotB.png --effect-input layer=matte.png` (layer image must match the source frame size) and animate `completion` 0..100. `property` picks Red, Green, Blue, Alpha, Luminance, Lightness, Hue or Saturation; `inverse_gradient` reveals bright pixels first; `blur` (0..100 px, 5-tap) smooths the gradient; `border_softness` 0..100% sets edge width; `auto_softness` adds a stateless +8% softness. Presets: luma_soft, red_hard, inverse_blur, alpha_auto, saturation_soft, full.
