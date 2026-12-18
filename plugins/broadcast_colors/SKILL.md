---
name: mainfx-broadcast-colors
description: mainfx-broadcast-colors usage notes for the NinoCut MainFX suite.
---

# Broadcast Colors

Use `com.themikudev.mainfx.broadcast_colors` to clamp colors to broadcast-legal peak amplitude (AE "Broadcast Colors").

- `broadcast_locale`: `NTSC` (default, 7.5 IRE setup) or `PAL` (0 IRE setup).
- `how_to_make_color_safe`: `Reduce Luminance` (default, scales unsafe pixels toward black), `Reduce Saturation` (scales chroma toward gray at constant luma), `Key Out Unsafe` (unsafe pixels become transparent), `Key Out Safe` (safe pixels become transparent). Static enums.
- `maximum_signal_amplitude` (IRE, 90..120, default 110, animatable): peak composite amplitude limit. Lower values alter more pixels; 110 allows typical headroom.
- Model: Rec.601 Y'UV, peak IRE = setup + span * (Y' + sqrt(U^2 + V^2)); pixels above the limit are unsafe. Yellow, cyan and green usually exceed 110 IRE; blue and red are usually safe.
- Presets: `ntsc_reduce_luminance`, `pal_reduce_luminance`, `ntsc_reduce_saturation`, `pal_reduce_saturation`, `ntsc_strict_100_ire`, `key_out_unsafe`, `key_out_safe`.
- Example: `--effect-preset key_out_unsafe` to preview which pixels exceed the limit, then switch back to `Reduce Luminance` or `Reduce Saturation`.
