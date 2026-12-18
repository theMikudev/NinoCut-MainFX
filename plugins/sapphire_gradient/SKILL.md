---
name: mainfx-sapphire-gradient
description: mainfx-sapphire-gradient usage notes for the NinoCut MainFX suite.
---

# Gradient

Use `com.themikudev.mainfx.sapphire_gradient` (Gradient, clean-room remake of Boris FX Sapphire Gradient) to draw a smooth linear multi-stop color gradient across the frame and optionally combine it with the current layer (source/background).

- **Gradient geometry**: `start` and `end` are vec2 locations in centered normalized layer coordinates (center [0,0], edges -1..+1, x right, y down). Defaults start [0, 0.596] (white) and end [0, -0.596] (black). `smooth_curve` 0..1 blends linear toward a smoothstep S-curve. `swap_colors` reverses direction.
- **Colors**: `start_color` (#ffffff), optional `mid_color1` (#b3b3b3), `mid_color2` (#808080), `mid_color3` (#333333) each enabled with `mid_colorN_enable`, and `end_color` (#000000). Enabled mids are evenly spaced in order between start and end.
- **Debanding**: `add_noise` adds deterministic gradient noise (1.0 = effective 8-bit debanding); `pre_scale_lights` and `pre_offset_darks` shape the noise pattern before colorization.
- **Grade**: `scale_lights`, `brightness`, `offset_darks` (-8..2; negative increases contrast), `hue_shift` (revolutions), `saturation` (0 = monochrome).
- **Background combine**: `bg_brightness` scales the source layer; `combine` = Grad Only (default), Mult, Add, Screen, Difference, Overlay. `input_opacity` = All Opaque | Normal | As Premult; `output_opacity` = Copy From Input (default) | All Opaque.
- **Mask**: optional input `mask` (--effect-input mask=<png>). Set `use_mask` true to enable it (false = none/full effect); `mask_use` Luma|Alpha, `blur_mask` Gaussian sigma in pixels (default 0.05, <=0.0501 skips blur), `invert_mask`. White mask = effect result, black = source clip.
- `show_start` / `show_end` are parity no-ops.

Presets: `classic_black_white`, `sunset_vertical`, `ocean_diagonal`, `tri_color_heat`, `multiply_background`, `add_fire`, `overlay_teal_magenta`, `masked_luma_noise` (pass mask input). Add Noise = 0 by default; use 1.0 to deband 8-bit output. Output is premultiplied rgba8, same dimensions. No extra inputs required.
