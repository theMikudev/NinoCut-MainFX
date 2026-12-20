---
name: mainfx-bcc-halftone
description: mainfx-bcc-halftone usage notes for the NinoCut MainFX suite.
---

# BCC Halftone

Use `com.themikudev.mainfx.bcc_halftone` to render images as rotated-grid printed halftone dots in B&W, RGB (additive light dots), CMY or CMYK (subtractive inks), with paper modes, per-plate colors/angles and a compact 2-tap pre-blur.

## Key parameters
- `shape` "Round" | "Square" | "Line" (default "Round"); `paper_mode` "Automatic" | "Color" | "Transparent" | "Original Image"; `color_scheme` "B&W" | "RGB" | "CMY" | "CMYK"; `channel_bw` "Luminance" | "Red" | "Green" | "Blue".
- `ht_scale` 1.5..64 px (default 8), `ht_aspect` 0.25..4 (default 1), `ht_smoothing` 0..100 (default 50), `low_limit` / `high_limit` 0..100 (default 0/100).
- `brightness` / `contrast` -100..100 (default 0); `x_point` / `y_point` 0..1 (default 0.5).
- `paper_color`, `red/green/blue_color`, `cyan/magenta/yellow/black_color`; angles `red_angle` 15, `green_angle` 75, `blue_angle` 0, `cyan_angle` 105, `magenta_angle` 75, `yellow_angle` 0, `black_angle` 45 (degrees).
- `pre_blur` 0..100 (default 0, 2-tap horizontal); `preserve_alpha` (default false; enable for titles/mattes); `premultiply` (default false); `mix_with_original` 0..100 (default 0).

## Presets
`classic_bw`, `newsprint`, `comic_pop`, `cmyk_print`, `rgb_light_screen`, `line_screen`, `square_matrix`, `transparent_dots`.

## Notes
- Single pass, source-sized premultiplied RGBA8, zero taps by default; only the active scheme's plates (1/3/4) are evaluated. Pre Blur adds one nearest RGB tap when active.
- Omitted documented controls: Post Blur, Deflicker (temporal), PixelChooser/Mocha and GPU Rendering. Dot functions, anti-alias curve, CMYK split and 2-tap pre-blur are clean-room approximations documented in README.md.
- Automatic paper is black for RGB and white for B&W/CMY/CMYK; set `preserve_alpha` true when screening footage with alpha.
