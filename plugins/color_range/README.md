# Color Range

NinoCut MainFX effect `com.themikudev.mainfx.color_range` (After Effects 27.0.1 Keying, catalog `fx-native-color-range`).

Color Range creates transparency by keying out a component-wise range of colors in the **Lab**, **YUV** or **RGB** color space (NinoCut also offers **HSV**). The range is centered on the **Key Color** and widened with per-component **Min** / **Max** reach sliders (L / Y / R / H, a / U / G / S, b / V / B / V). **Fuzziness** softens the boundary outside the hard range box, **Invert Matte** flips the selection, and **View** switches between the keyed image and an opaque matte preview.

## After Effects reference
After Effects 27.0.1 -> Keying -> Color Range (catalog `fx-native-color-range`). Adobe documents Color Space (Lab, YUV, RGB), Key Color eyedropper, plus/minus eyedroppers that add or subtract sampled colors/shadings from the keyed range, Fuzziness (softness of edges between transparent and opaque regions), and Min / Max sliders for each component (L/a/b, Y/U/V, R/G/B). Adobe does not publish numeric defaults, ranges or the internal range formula. The effect is listed as 8-bpc only, with multi-frame rendering yes and no GPU flag. Adobe notes it suits screens with more than one color or unevenly lit blue/green screens, and still recommends Keylight first.

## NinoCut implementation and formulas
- **Input/output**: premultiplied RGBA8 in/out, same dimensions. Straight RGB = premultiplied RGB / alpha (0 when alpha is 0), clamped 0..1. No extra inputs; single shader, no passes, 1 sample per pixel.
- **Color space conversions** (pixel and key color):
  - **Lab**: sRGB to linear (`c <= 0.04045 ? c/12.92 : pow((c+0.055)/1.055, 2.4)`), linear sRGB to CIE XYZ D65 (matrix 0.4124564/0.3575761/0.1804375; 0.2126729/0.7151522/0.0721750; 0.0193339/0.1191920/0.9503041), reference white Xn 0.95047, Yn 1, Zn 1.08883, `f(t) = t > 0.008856 ? pow(t, 1/3) : 7.787*t + 16/116`, L* = 116 f(Y) - 16, a* = 500 (f(X) - f(Y)), b* = 200 (f(Y) - f(Z)). Components are normalized to 0..1: `L*/100`, `(a*+128)/255`, `(b*+128)/255` and clamped.
  - **YUV**: BT.709 Y'CbCr: Y = 0.2126 R + 0.7152 G + 0.0722 B; U = 0.5 + (B - Y)/1.8556; V = 0.5 + (R - Y)/1.5748 (all 0..1).
  - **RGB**: R, G, B in 0..1.
  - **HSV** (NinoCut extension): H/360, S = (max-min)/max (0 at black), V = max, all 0..1.
- **Key-centered range**: for component c, hard range = `[key_c - min_c, key_c + max_c]` with `min_c`, `max_c` in 0..1. This replaces the AE eyedroppers: move `key_color` to choose the center and use Min/Max as the reach below/above it; plus/minus multi-color lists are not implemented.
- **Soft selection**: per component outside distance `e_c = max(v_c - hi_c, lo_c - v_c, 0)`; combined `ed = sqrt(e1^2 + e2^2 + e3^2) / sqrt(3)`. Keep matte = `smoothstep(0, fuzziness/100, ed)`: 0 inside the box (transparent/keyed), 1 beyond the fuzziness band (opaque). With `fuzziness = 0` the result is a hard step (0 inside the box, 1 outside).
- **Invert Matte**: matte = `1 - keep` when enabled.
- **View**: Final Output keeps straight source RGB and outputs alpha = `source_alpha * matte` with RGB re-premultiplied; Matte outputs opaque grayscale `(matte, matte, matte, 1)` after Invert Matte.
- **Defaults (NinoCut choices; AE does not publish them)**: Color Space Lab, Key Color #00ff00, Min/Max reach 0.25 for all three components, Fuzziness 20, Invert Matte off, View Final Output.
- **Limits / simplifications**: no interactive eyedroppers (Key Color + Min/Max reaches replace them); Min/Max sliders are relative reaches around the key color, not AE's absolute component readouts; Lab `a*`/`b*` outside -128..127 clamp to 0..1; YUV is BT.709 (Adobe does not specify the matrix); HSV is a NinoCut extension beyond the documented Lab/YUV/RGB options. Output RGBA8, same dimensions.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| color_space | enum | "Lab" | Lab, YUV, RGB, HSV | Color space the keyed range is defined in. Lab, YUV and RGB are the AE-documented spaces; HSV (H/360, S, V) is a NinoCut extension. AE does not publish a default; NinoCut default Lab. |
| key_color | color | "#00ff00" | color | Sampled key color. Its components in the selected space are the center of the keyed range (replaces the AE Key Color eyedropper). NinoCut default #00ff00. |
| min_c1 | float | 0.25 | 0..1 (normalized reach below key) | Lower reach of component 1 (Lab L/100, YUV Y, RGB R, HSV H/360) below the key color component: range starts at key_c1 - min_c1. |
| max_c1 | float | 0.25 | 0..1 (normalized reach above key) | Upper reach of component 1 above the key color component: range ends at key_c1 + max_c1. |
| min_c2 | float | 0.25 | 0..1 (normalized reach below key) | Lower reach of component 2 (Lab (a+128)/255, YUV U=Cb+0.5, RGB G, HSV S) below the key color component. |
| max_c2 | float | 0.25 | 0..1 (normalized reach above key) | Upper reach of component 2 above the key color component. |
| min_c3 | float | 0.25 | 0..1 (normalized reach below key) | Lower reach of component 3 (Lab (b+128)/255, YUV V=Cr+0.5, RGB B, HSV V) below the key color component. |
| max_c3 | float | 0.25 | 0..1 (normalized reach above key) | Upper reach of component 3 above the key color component. |
| fuzziness | float | 20 | 0..100 (percent of space diagonal) | Softness outside the hard range box: 0 gives a hard edge, values above 0 create a smoothstep ramp from the box edge to an outside distance of fuzziness/100 (normalized by sqrt(3)). |
| invert_matte | bool | false | bool | Inverts the resulting matte (keeps the keyed range instead of removing it). |
| view | enum | "Final Output" | Final Output, Matte | Final Output renders the keyed image; Matte previews the resulting matte as opaque grayscale (white = opaque, black = transparent). |

## Presets

| Preset | Description |
| --- | --- |
| lab_green_screen | Lab range around #00ff00 with 0.15..0.20 reaches and 25% fuzziness. |
| rgb_green_screen | RGB cube range around #00ff00 (R 0..0.2, G 0.8..1, B 0..0.2). |
| yuv_blue_screen | YUV range around blue #0000ff for uneven blue screens. |
| hsv_green_screen | HSV hue-band key around green (hue reach 0.08 each side, NinoCut extension). |
| wide_rgb_range | Wide RGB range (0.35 reach per component, 40% fuzziness) for multi-shade screens. |
| soft_lab_range | Very soft Lab range for smoke, shadows and glass (fuzziness 60, 0.12..0.15 reaches). |
| matte_view | Preview the Lab green-screen matte as opaque grayscale. |
| invert_matte | Invert the RGB green range (keeps only the keyed range). |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/color_range' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/color_range' --json
```

License MIT. Original NinoCut DSL v3 implementation.
