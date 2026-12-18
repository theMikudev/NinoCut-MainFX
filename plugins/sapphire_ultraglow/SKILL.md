---
name: mainfx-sapphire-ultraglow
description: mainfx-sapphire-ultraglow usage notes for the NinoCut MainFX suite.
---

# UltraGlow

Clean-room v3 remake of Boris FX Sapphire UltraGlow (catalog fx-sapphire-ultraglow, id com.themikudev.mainfx.sapphire_ultraglow). Thresholded bright source areas generate primary glow + secondary after glow + narrow streaks, combined with Source/Background.

- Defaults: brightness 1.8, color #ffffff, threshold 0.4, glow_width 0.371, glow_falloff 0.35, glow_bias 0, width_x/y 1, width_red/green/blue 1, subpixel on, show Result, after_glow_width 0.808, after_glow_color #ffffff, after_glow_stretch_x 0.3, after_glow_stretch_y 0.1, horizontal/vertical_streaks 0.25, combine Screen, affect_alpha 1.
- Presets: soft_glow, dreamy_bloom, anamorphic_streaks, spectral_falloff, dusty_atmosphere, alpha_glow_under.
- Optional inputs: `--effect-input background=<img>` (background clip, scaled by bg_brightness) and `--effect-input matte=<img>` with `--effect-params '{"use_matte":true}'` (matte scales/tints glow source before threshold; invert_matte inverts it).
- Use show="Threshold" to preview the thresholded glow source. Set brightness 0 to pass the source through. Glow From Alpha 1 creates untinted glows from alpha; Glow Under Source 1 places the source over the glow.
- Read README.md for formulas, clean-room approximations and the omitted Highlights group.
