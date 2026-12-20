---
name: mainfx-sapphire-distortrgb
description: mainfx-sapphire-distortrgb usage notes for the NinoCut MainFX suite.
---

# DistortRGB

Use `com.themikudev.mainfx.sapphire_distortrgb` to warp red, green and blue channels by different amounts along a lens height gradient (clean-room Sapphire DistortRGB remake).

- **Lens/Warp:** default lens = source straight luminance; enable `use_lens_input` + `--effect-input lens=<image>` for a map. `blur_lens` (0..50 px, default 0.4), `amount` (-10..10, default 1), `rotate_warp_dir` (-360..360 deg), `amount_rel` (clamp 0..4), `wrap_x`/`wrap_y` No/Tile/Reflect (default Reflect/Reflect), `filter` true = bilinear.
- **Channels:** `warp_red` (0.5), `warp_green` (0.75), `warp_blue` (1.0), each -4..4. Each output channel samples its own source channel at its own displaced coordinate; alpha follows the green (middle) tap. Equal warps or zero displacement fall back to a single source sample.
- **Matte/Opacity/Crop:** enable `use_matte` + `--effect-input matte=<image>`; `matte_use` Luma/Alpha, `blur_matte` (0..50 px), `invert_matte`. `opacity` Normal/All Opaque/As Premult. `crop_top/bottom/left/right` (0..4096 px) output transparent black.
- **Presets:** default_rgb, strong_fringe, inverted_green, wide_rgb, fine_zoom, lens_map_rgb (needs lens input), tile_wrap_fringe, masked_rgb (needs matte input).
- **Limits:** RGBA8 premultiplied, same dimensions, 2 passes + shader, 3 channel taps (6 channel reads), early-outs for crop/mask/zero displacement/equal warps; fuel `min(2B, 200M + px*1024)`.
