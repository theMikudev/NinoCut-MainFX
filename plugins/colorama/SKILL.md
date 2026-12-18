---
name: mainfx-colorama
description: mainfx-colorama usage notes for the NinoCut MainFX suite.
---

# Colorama

Use `com.themikudev.mainfx.colorama` to remap luminance/color attributes onto a palette cycle (After Effects Colorama).

- Core: `get_phase_from` (Zero, Intensity default, Red, Green, Blue, Hue, Lightness, Saturation, Alpha), `output_cycle` (v3 gradient 2..8 stops; default 7-stop Hue Cycle where 0 -> red, 0.5 -> cyan), `cycle_repetitions` (1..16), `phase_shift` (-360..360 degrees, animatable), `interpolate_palette` (off = 8 posterized bands).
- Optional second phase: pass `--effect-input add_phase=layer.png` and set `add_phase_from`; combine with `add_mode` Wrap/Clamp/Average/Screen.
- Output: `modify` = RGB (default), Hue, Saturation, Lightness or None; `modify_alpha` maps alpha from the gradient alpha; `change_empty_pixels` lets alpha-0 pixels be revealed; `composite_over_layer` composites the modified pixel over the original; `blend_with_original` 0..100%.
- Restrict changes with `matching_mode` Off/RGB/Chroma + `matching_color`, `matching_tolerance` (0..1; 1 = all match), `matching_softness`, and optional `--effect-input mask_layer=matte.png` with `use_mask_layer` true.
- Limits: Output Cycle is a v3 gradient capped at 8 stops (AE allows 1-64 triangles); non-interpolated mode quantizes to 8 bands; defaults are NinoCut choices.
- Presets: `hue_cycle`, `fire`, `ice`, `two_cycles`, `phase_shift_90`, `posterized`, `recolor_hue_only`, `half_blend`, `alpha_fade`, `composite_over`. Animate `phase_shift` for cycling colors.
