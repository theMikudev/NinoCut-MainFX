---
name: mainfx-bcc-correct-selected-color
description: mainfx-bcc-correct-selected-color usage notes for the NinoCut MainFX suite.
---

# BCC Correct Selected Color

Adjusts only a selected range of colors, leaving colors outside the range unaffected.

- Main params: `view` (`Output`, `Matte`, `Source`); `color_matching` (`RGB`, `HSL`, `Chroma`, `Hue`; default `Chroma`); `selected_color` (default `#3a7bd5`); `color_range` (0..100, default 25; 0 = exact match only); `blend` (0..100 feather, default 25); `blur_matte` (px), `choke` (-100..100), `reverse_color_range`; correction `brightness` (default 8), `contrast`, `hue` + `hue_fine`, `saturation` (default 25), `output_black` (0), `output_white` (100); `blur_amount` (px), `blur` (`Post Correct`, `Pre Correct`, `Off`; default `Off`), `blur_quality` (compat); `mix_with_original` (0..100, default 0).
- Selection: normalized distance `d` 0..1. RGB: `sqrt(mean((c-target)^2))`. HSL: hue circular diff weighted by `min(S,S_t)`, plus saturation and 0.5*lightness differences, /sqrt(1.5). Chroma: hue term + saturation diff /sqrt(1.25). Hue: `2*circular_hue_diff`. `radius = color_range/100`; if range 0, `matte = 1` only when `d <= 0.000001`; else with Blend>0, `matte = 1 - smoothstep(max(radius-blend/200, 0), radius+blend/200, d)`; with Blend 0 hard step. Reverse inverts matte.
- Matte treatment: `blur_matte > 0` applies 5-point cross blur (0.4 centre + 0.15 at +/-round(px)). Positive `choke`: `(m - 0.5*c) / max(1 - 0.5*c, 0.5)`; negative: `m * (1 + 0.75*(-c))`.
- Color Correction inside matte: brightness adds `brightness/200`; contrast `0.5 + (c-0.5)*(1 + contrast/100)`; hue rotates by `hue + hue_fine` degrees with a closed-form matrix; saturation scales chroma around Rec.709 luma by `1 + saturation/100`; Output Black/White remaps `obl + (owh - obl)*c`. Final `out = mix(source, corrected, matte)`, then Mix with Original.
- Blur: low-tap 5-point cross (centre 0.4, 4 neighbours at +/-round(px) 0.15 each). `Post Correct` blurs source in premultiplied space before correction; `Pre Correct` corrects first, then blurs the corrected pass in final shader. `blur_quality` is compatibility-only.
- Presets: `blue_sky_boost`, `skin_tone_warm`, `lush_foliage`, `red_rescue`, `teal_uniform`, `desaturate_yellows`, `matte_preview`, `reverse_protect_skin`, `soft_blue_matte`, `post_blur_selected`.
- Example: `--effect-preset blue_sky_boost` or `--effect-params '{"color_matching":"HSL","selected_color":"#d99a7c","color_range":20,"saturation":15,"mix_with_original":25}'`.
- Fuel: 2 passes + final shader. Pass 1 has zero image taps. Pass 2 uses 5 optional pass taps for matte blur or 20 source taps for Post blur only when active; final shader uses 15 optional pass taps for Pre blur only when active. Early-outs: Output view with neutral correction and no blur, Mix with Original 100, or transparent pixel passes through. Neutral defaults are not identity by design (defaults target blue with brightness +8/saturation +25).
