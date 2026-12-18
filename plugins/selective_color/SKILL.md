---
name: mainfx-selective-color
description: mainfx-selective-color usage notes for the NinoCut MainFX suite.
---

# Selective Color

Use `com.themikudev.mainfx.selective_color` for CMYK selective color corrections (After Effects / Photoshop Selective Color).

- Controls: `method` (`Relative` default or `Absolute`), `colors` (Reds, Yellows, Greens, Cyans, Blues, Magentas, Whites, Neutrals, Blacks), and animatable sliders `cyan`, `magenta`, `yellow`, `black` (-100..100%).
- Formula: straight RGB -> CMYK (`K=1-max`, `C=(1-R-K)/(1-K)` etc.); selected range weight from HSL tone shares (Whites light, Blacks dark, Neutrals low-saturation midtones) and triangular 60-degree chromatic hue bands; Relative: `ink*(1+adj*w)`; Absolute: `ink+adj*w`; back to RGB `(1-C)(1-K)` etc.
- Relative cannot change pure white (all inks 0); use Absolute for Whites/Blacks K adjustments. Only the selected range is modified; other ranges have weight 0.
- Presets: `less_cyan_greens`, `warmer_reds`, `cooler_blues`, `yellow_yellows`, `absolute_whites_black`, `lift_blacks`, `neutral_warmth`, `magenta_pop`.
- Approximation: RGB/HSL membership weights and single-range sliders; no CMYK profile conversion. Alpha preserved, no extra inputs, output rgba8.
