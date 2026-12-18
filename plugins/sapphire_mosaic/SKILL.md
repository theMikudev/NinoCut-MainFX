---
name: mainfx-sapphire-mosaic
description: mainfx-sapphire-mosaic usage notes for the NinoCut MainFX suite.
---

# Mosaic

Use `com.themikudev.mainfx.sapphire_mosaic` to pixelate a clip into rectangular blocks with a clean-room Sapphire 2027 Mosaic control set.

- `pixel_frequency` (1..4096, default 40): block columns across the frame width; larger = smaller pixels.
- `pixel_rel_height` (0.01..64, default 1): block height relative to width; >1 taller bricks, <1 wider tiles.
- `pixel_shift` (vec2 pixels, default [0,0]): translates the block pattern.
- `smooth_colors` (0..256 px Gaussian sigma, default 0): blurs the source before pixelating for calmer, less flickery block colors.
- `mix_with_source` (0..1, default 0): 0 = mosaic result, 1 = original unblurred source.
- Optional Matte: set `use_matte=true` and pass `--effect-input matte=<image>`. `matte_use` Luma|Alpha, `blur_matte` (0..256 px sigma), `invert_matte`. The matte is evaluated per block center so blocks fade whole.
- `opacity`: Normal (straight processing, default), As Premult, All Opaque.
- Crop: `crop_top`/`crop_bottom`/`crop_left`/`crop_right` in pixels, `wrap_x`/`wrap_y` No|Tile|Reflect.

Presets: `classic`, `wide_tiles`, `tall_bricks`, `soft_blocks`, `shifted_bricks`, `half_mix`, `crop_tile`.

Example: `--effect-plugin com.themikudev.mainfx.sapphire_mosaic --effect-preset classic` or `--effect-params '{"pixel_frequency":12,"pixel_rel_height":0.5,"smooth_colors":1.5}'`.
