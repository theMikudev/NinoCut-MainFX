---
name: mainfx-sapphire-distortchroma
description: mainfx-sapphire-distortchroma usage notes for the NinoCut MainFX suite.
---

# DistortChroma

Use `com.themikudev.mainfx.sapphire_distortchroma` to warp chrominance through a lens gradient like a prism (clean-room Sapphire DistortChroma remake).

- **Lens/Warp:** default lens = source straight luminance; enable `use_lens_input` + `--effect-input lens=<image>` for a map. `blur_lens` (0..50 px, default 0.4), `amount` (-10..10, default 1), `rotate_warp_dir` (-360..360 deg), `amount_rel` (clamp 0..4), `wrap_x`/`wrap_y` No/Tile/Reflect (default Reflect/Reflect), `filter` true = bilinear.
- **Spectrum:** `warp_red` (default 0.5) and `warp_blue` (default 1), both -4..4, set the displacement multipliers at the spectral ends; `steps` 3..100 (default 8) is clamped to **effective 3..12** for fuel. `color1`/`color2`/`color3` (default red/green/blue) weight the red-end, middle and blue-end samples via triangular basis functions normalized per channel; `white_balance` normalizes each channel's colors to sum to 1. Equal warps or zero displacement use a single sample.
- **Matte/Opacity/Crop:** enable `use_matte` + `--effect-input matte=<image>`; `matte_use` Luma/Alpha, `blur_matte` (0..50 px), `invert_matte`. `opacity` Normal/All Opaque/As Premult. `crop_top/bottom/left/right` (0..4096 px) output transparent black.
- **Presets:** default_prism, rgb_split, inverted_red, warm_cool_balance, rainbow_prism, fine_chroma, lens_map_prism (needs lens input), masked_prism (needs matte input).
- **Limits:** RGBA8 premultiplied, same dimensions, 2 passes + shader, bounded loop <=12 samples, early-outs for crop/mask/zero displacement/equal warps; fuel `min(2B, 200M + px*1024)`.
