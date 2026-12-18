---
name: mainfx-change-to-color
description: mainfx-change-to-color usage notes for the NinoCut MainFX suite.
---

# Change to Color

Use `com.themikudev.mainfx.change_to_color` for HLS color replacement (After Effects "Change to Color", formerly Change Color HLS).

- Main: `from_color` (center of range), `to_color` (target), `change` (Hue, Saturation, Lightness, Hue & Lightness, Hue & Saturation), `change_by` (To Color direct replacement vs Transforming To Color weighted by closeness to From), `change_percent` (0..100 overall strength), `view_correction_matte` (grayscale matte view).
- Matching: `hue_tolerance`, `lightness_tolerance`, `saturation_tolerance` (0..100%) plus `softness` (0..100%). A pixel is fully matched only when all three HSL differences are inside their tolerances; mask = min of the three smoothstep weights.
- Formula: k = mask * change_percent/100; for Transforming To Color k is multiplied by (1 - normalized max distance). Selected HLS attributes move toward To (hue via shortest circular path), then HSL -> RGB; alpha preserved.
- Presets: `red_to_green_hue`, `green_to_yellow_hls`, `red_to_gray_saturation`, `sky_lighten`, `orange_to_crimson_hs`, `half_change`, `matte_view`.
- No extra inputs, output rgba8 same dimensions. NinoCut defaults are used where Adobe defaults are undocumented.
