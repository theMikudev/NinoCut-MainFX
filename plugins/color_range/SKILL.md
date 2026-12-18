---
name: mainfx-color-range
description: mainfx-color-range usage notes for the NinoCut MainFX suite.
---

# Color Range

Use `com.themikudev.mainfx.color_range` to key a component-wise color range in Lab, YUV, RGB or HSV.

- Controls: color_space (Lab, YUV, RGB, HSV; default Lab), key_color (#00ff00; center of the range in the chosen space), min_c1/max_c1, min_c2/max_c2, min_c3/max_c3 (0..1 reach below/above the key color component for L/Y/R/H, a/U/G/S, b/V/B/V), fuzziness (0..100%, default 20; soft ramp outside the box), invert_matte, view (Final Output, Matte).
- Formula: normalized components: Lab L*/100, (a*+128)/255, (b*+128)/255 (D65); YUV BT.709 Y, Cb+0.5, Cr+0.5; RGB 0..1; HSV H/360, S, V. Hard box [key-min, key+max]; outside distance ed = |e|/sqrt(3); keep matte = smoothstep(0, fuzz/100, ed) (hard step at fuzz=0). Invert -> 1-matte. Final Output premultiplies straight RGB by source_alpha*matte; Matte outputs opaque grayscale.
- Limits: AE plus/minus eyedroppers are not implemented (use key_color and Min/Max reaches); Min/Max are relative reaches, not absolute values; HSV is a NinoCut extension; YUV uses BT.709. Defaults are NinoCut choices.
- Presets: lab_green_screen, rgb_green_screen, yuv_blue_screen, hsv_green_screen, wide_rgb_range, soft_lab_range, matte_view, invert_matte.
- No extra inputs; rgba8, same dimensions.
