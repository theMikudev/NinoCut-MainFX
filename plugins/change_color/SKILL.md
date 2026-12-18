---
name: mainfx-change-color
description: mainfx-change-color usage notes for the NinoCut MainFX suite.
---

# Change Color

Use `com.themikudev.mainfx.change_color` to recolor one color range without touching the rest. Set `color_to_change` (default #ff0000), choose `match_colors` = `RGB`, `Hue` (ignores saturation/brightness) or `Chroma` (ignores luminance), and shape the range with `matching_tolerance` (0..100%, core) and `matching_softness` (0..100%, falloff). Matched pixels get `hue_transform` (-360..360 deg), `lightness_transform` (-100..100%) and `saturation_transform` (-100..100%, -100 = gray). `invert_color_correction_mask` flips the affected region. `view` = `Corrected Layer` or `Color Correction Mask` (grayscale matte, white = changed most). Presets: red_to_blue, blues_to_cyan, desaturate_greens, warm_shift_skin, mask_view.
