---
name: mainfx-sapphire-distortblur
description: mainfx-sapphire-distortblur usage notes for the NinoCut MainFX suite.
---

# DistortBlur

Use `com.themikudev.mainfx.sapphire_distortblur` to blur footage along a lens height gradient, optionally with non-blurred lens warp (clean-room Sapphire DistortBlur remake).

- **Lens:** default uses source straight luminance; enable `use_lens_input` with `--effect-input lens=<image>` for an external map. `blur_lens` (0..50 px, default 0.4) smooths height before the 4-tap gradient.
- **Blur/Warp:** gradient is rotated by `rotate_blur_dir` (-360..360 deg) and scaled by `amount_rel` (clamp 0..4). `blur_amount` (0..10, default 1) sets a 5-tap line blur (k = -1,-0.5,0,0.5,1, half-length 24 px per unit slope). `warp_amount` (-10..10, default 0) adds non-blurred warp (32 px per unit slope). `subpixel` true = bilinear fractional taps, false = rounded nearest taps. `wrap_x`/`wrap_y` No/Tile/Reflect (default Reflect/Reflect).
- **Matte/Opacity/Crop:** enable `use_matte` + `--effect-input matte=<image>`; `matte_use` Luma/Alpha, `blur_matte` (0..50 px), `invert_matte`. `opacity` Normal/All Opaque/As Premult. `crop_top/bottom/left/right` (0..4096 px) output transparent black.
- **Presets:** default_distortblur, directional_smear, warp_plus_blur, glass_twist, subtle_warp, crisp_no_subpixel, lens_map_blur (needs lens input), masked_blur (needs matte input).
- **Limits:** RGBA8 premultiplied, same dimensions, 2 passes + shader, 5 blur taps, early-outs for crop/matte/zero amounts/zero blur radius; fuel `min(2B, 200M + px*1024)`.
