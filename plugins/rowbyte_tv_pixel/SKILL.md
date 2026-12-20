---
name: mainfx-rowbyte-tv-pixel
description: mainfx-rowbyte-tv-pixel usage notes for the NinoCut MainFX suite.
---

# Rowbyte TV Pixel

Use `com.themikudev.mainfx.rowbyte_tv_pixel` to pixelate footage or graphics into an RGB subpixel LCD matrix (Red/Green/Blue vertical stripes with dark gaps).

- Grid: `pixel_width` (2..64 px, default 12), `pixel_height` (2..64 px, default 8); each cell takes one nearest source sample at its center.
- Clean-room stripe controls: `subpixel_gap` (0..50%, default 14 black-matrix gap), `subpixel_gain` (50..300%, default 160 brightness compensation for the single lit stripe).
- Background: `fill_background` (default false = transparent gaps), `bg_color` (`#rrggbb`/`#rrggbbaa`, alpha = gap opacity).
- Mix: `blend_original` (0 = RGB subpixel result, 100 = original).
- Presets: `lcd_rgb_stripes`, `crt_sharp_pixels`, `led_wall`, `retro_rgb_tv`, `transparent_overlay`, `bold_macro_pixels`, `subtle_lcd_screen`.
- Output premultiplied RGBA8, source-sized. For an LCD overlay on top of footage keep `fill_background` off (transparent gaps) or use `transparent_overlay`; raise `subpixel_gain` if stripes look dim.
- Fuel: single shader, 4 nearest taps, no passes/loops. No CLI renders were run in this wave.
- Clean-room approximation of Rowbyte TV Pixel; defaults/ranges/formulas are explicit NinoCut definitions.
