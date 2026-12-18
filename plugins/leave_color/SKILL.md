---
name: mainfx-leave-color
description: mainfx-leave-color usage notes for the NinoCut MainFX suite.
---

# Leave Color

Use `com.themikudev.mainfx.leave_color` for selective-color / color-splash looks: colors similar to `color_to_leave` stay colored while others desaturate toward Rec.709 gray by `amount_to_decolor` (0..100%, default 100). `tolerance` 0..100% (0 = exact match only, 100 = no change) and `edge_softness` 0..100% shape the match mask. `match_colors` = `Using RGB` (strict, luminance counts) or `Using HSB` (hue-dominated, keeps all shades of a hue). Alpha preserved. Presets: red_keep_rgb, blue_keep_hsb, green_partial, amber_soft_keep.
