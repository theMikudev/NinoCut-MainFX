---
name: mainfx-bcc-multi-star
description: mainfx-bcc-multi-star usage notes for the NinoCut MainFX suite.
---

# BCC Multi-Star

Use `com.themikudev.mainfx.bcc_multi_star` to turn bright image highlights into multi-point star glints with optional under-source placement and a full color grade.

Key controls:
- Multi-Star Group: `blend` (Screen/Add), `brightness` 0..400%, `spokes` 2..8 (default 6), `size` 0..100%, `angle` -180..180, `color`, `mix_with_original`.
- Matte Group: `matte_position` 0..100% (highlights vs shadows), `matte_range` 0..100% (matte width), `star_under_source` bool.
- Color Correct Group: `hue`, `saturation`, `color_brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue` (all neutral at defaults).

Presets: `six_point_screen`, `add_warm_glint`, `cool_cross`, `under_source_title`, `eight_spoke_gold`, `punchy_color_grade`.

Tips:
- Raise `matte_position` and lower `matte_range` (e.g. 80 / 20) to restrict stars to the brightest specular highlights.
- Use `star_under_source` on logos, text or cut-out foreground so stars only show through transparent regions.
- Animate `angle` with linear keyframes for slowly rotating stars, or `brightness` for twinkle accents.
- Spokes 6-8 use a faster 2-distance gather; 2-5 spokes use 3 distances for smoother long rays.
