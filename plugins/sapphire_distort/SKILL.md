---
name: mainfx-sapphire-distort
description: mainfx-sapphire-distort usage notes for the NinoCut MainFX suite.
---

# Distort

Use `com.themikudev.mainfx.sapphire_distort` to warp footage through a lens height field (clean-room Sapphire Distort remake).

- **Lens:** default uses source straight luminance as height (Lens = None fallback). For an external height map enable `use_lens_input` and pass `--effect-input lens=<image>`. `blur_lens` (0..50 px, default 0.4) smooths the height with a 5-tap cross Gaussian before the 4-tap gradient.
- **Warp:** displacement = rotated gradient * `amount_rel` (clamped 0..4) * `amount` (-10..10, default 1) * 32 px, sampled at `(x-dx, y-dy)`. `fine` true scales displacement by 0.01. `rotate_warp_dir` (-360..360 deg). `filter` default true (bilinear), `wrap_x`/`wrap_y` No/Tile/Reflect (default Reflect/Reflect).
- **Matte/Opacity/Crop:** enable `use_matte` + `--effect-input matte=<image>`; `matte_use` Luma/Alpha, `blur_matte` (0..50 px), `invert_matte`. `apply_mask` Post-effect (default blend at output pixel) or Pre-effect (multiplies warped sample and, with `mask_lens`, lens height); `mask_lens` default false. `opacity` Normal/All Opaque/As Premult. `crop_top/bottom/left/right` (0..4096 px) output transparent black.
- **Presets:** default_distort, strong_glass, fine_expand, twisted_warp, aniso_warp, lens_map (needs lens input), tile_wrap, pre_effect_matte (needs matte input).
- **Limits:** RGBA8 premultiplied, same dimensions, 2 passes + shader, compact taps, early-outs for crop/mask/zero displacement; fuel `min(2B, 200M + px*1024)`.
