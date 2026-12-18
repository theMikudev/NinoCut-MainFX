# Color Difference Key

NinoCut MainFX effect `com.themikudev.mainfx.color_difference_key` (After Effects 27.0.1 Keying, catalog `fx-native-color-difference-key`).

Color Difference Key creates transparency from two partial mattes that start from opposite color references. **Matte Partial B** measures how far each pixel is from the **Key Color**; **Matte Partial A** measures how far each pixel is from a second, different color (**Color A**, screen/matte color). Both raw differences are normalized by the color distance from the background reference **Color B** to the respective key color, passed through the shared Matte In/Out Black/White levels and Gamma, multiplied into the final matte (`A * B`), and optionally inverted. **View** shows Final Output, the combined Matte, or Partial A / Partial B.

## After Effects reference
After Effects 27.0.1 -> Keying -> Color Difference Key (catalog `fx-native-color-difference-key`). Adobe documents: Key Color (default blue, exact value not published), View (`[A, B, Matte] Corrected, Final`; `Matte Corrected`; `Uncorrected`; `Corrected`; `Final Output`; other views referenced but not listed; Final Output must be selected before closing Effect Controls for transparency to render), Color Matching Accuracy (Faster; More Accurate - slower but better on screens that are not a primary red, blue or yellow), matte thumbnail buttons (alpha matte, Partial Matte A, Partial Matte B), and Matte Controls with Matte in Black, Matte in White and Matte Gamma for each matte (partial A, partial B and final) plus Black/White eyedroppers. Adobe's article says Matte Partial B bases transparency on the key color, Matte Partial A bases it on areas without a second, different color, and combining the two mattes into a third gives the final alpha. Adobe does not publish numeric defaults, ranges, or the internal matching formulas. Supported bit depths are 8 and 16 bpc (no 32-bit or GPU flag), multi-frame rendering yes. Adobe recommends Spill Suppressor, Simple Choker or Matte Choker after keying.

## NinoCut implementation and formulas
- **Input/output**: premultiplied RGBA8 in and out, same dimensions. Straight source RGB = premultiplied RGB / alpha (0 when alpha is 0), clamped 0..1. No extra inputs; single shader, no passes, 1 sample per pixel.
- **Color metric** `metric(p, q)`: **Faster** = Euclidean RGB distance `sqrt(dr^2 + dg^2 + db^2)`; **More Accurate** = luma-weighted `sqrt(0.2126*dr^2 + 0.7152*dg^2 + 0.0722*db^2)` (Rec.709 weights). The same metric is used for numerator and denominator, so the ratio is scale-free.
- **Raw partial mattes** (0 = transparent, 1 = opaque):
  - `Raw B = clamp(metric(pixel, key_color) / max(metric(color_b, key_color), 0.002), 0, 1)`
  - `Raw A = clamp(metric(pixel, color_a) / max(metric(color_b, color_a), 0.002), 0, 1)`
  A pixel equal to Key Color (or Color A) gives raw 0; a pixel equal to Color B gives raw 1; farther pixels clamp to 1. The 0.002 floor only prevents division by zero when color_b equals a key color.
- **Matte levels and gamma** (shared by Partial A and Partial B): with `ib = matte_in_black`, `iw = matte_in_white`, `ob = matte_out_black`, `ow = matte_out_white`, `gm = gamma`: if `iw > ib + 0.0001` then `t = pow(clamp((raw - ib) / (iw - ib), 0, 1), 1 / gm)`, else hard threshold `t = raw > ib ? 1 : 0`; corrected partial = `clamp(ob + t * (ow - ob), 0, 1)`. Gamma > 1 raises matte values, gamma < 1 lowers them.
- **Combination**: final matte = `clamp(Partial A * Partial B, 0, 1)` (a pixel must be opaque in both partial mattes). **Invert Matte** on gives `1 - final matte`.
- **View**: **Final Output** keeps straight source RGB and outputs alpha = `source_alpha * final_matte` with RGB re-premultiplied; **Matte** outputs opaque grayscale `(final_matte, final_matte, final_matte, 1)` including Invert Matte; **Partial A** / **Partial B** output the levels-corrected partial mattes as opaque grayscale (before combination and invert).
- **Defaults (NinoCut choices; AE does not publish them)**: Key Color #0000ff, Color A #00ff00, Color B #000000, Color Matching Accuracy Faster, View Final Output, Matte In Black 0, Matte In White 1, Matte Out Black 0, Matte Out White 1, Gamma 1, Invert Matte off.
- **Limits / simplifications**: AE's interactive eyedroppers and matte thumbnail buttons are UI tools and are not available as declarative parameters; NinoCut has one Key Color swatch and two reference color swatches instead. AE exposes separate Black/White/Gamma controls for Partial A, Partial B and the final matte; NinoCut applies one shared Matte In/Out Black/White + Gamma set to both partial mattes. AE's multi-panel View entries (`[A, B, Matte] Corrected, Final`, `Matte Corrected`, `Uncorrected`, `Corrected`) are collapsed into four single-image views (Final Output, Matte, Partial A, Partial B). The closed-form distance/ratio model is a NinoCut choice because Adobe does not document the internal algorithm. Output is RGBA8, same dimensions.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| key_color | color | "#0000ff" | color | Color to key out (reference for Matte Partial B). AE documents a default blue color (exact value not published); NinoCut default #0000ff. |
| color_a | color | "#00ff00" | color | Second, different color used for Matte Partial A (screen / matte color). NinoCut default #00ff00. |
| color_b | color | "#000000" | color | Background reference color at which both raw partial mattes reach ratio 1 (opaque). NinoCut default #000000. |
| color_matching_accuracy | enum | "Faster" | Faster, More Accurate | Faster uses unweighted RGB Euclidean distance; More Accurate uses Rec.709 luma-weighted RGB distance sqrt(0.2126 dr^2 + 0.7152 dg^2 + 0.0722 db^2) for non-primary screens. AE documents the two options; the exact NinoCut metrics are NinoCut choices. |
| view | enum | "Final Output" | Final Output, Matte, Partial A, Partial B | Final Output shows the keyed image; Matte shows the combined final matte; Partial A / Partial B show the corrected partial mattes as opaque grayscale (white = opaque, black = transparent). |
| matte_in_black | float | 0 | 0..1 (0..1) | Input black point applied to both raw partial mattes: raw values at or below this become 0. |
| matte_in_white | float | 1 | 0..1 (0..1) | Input white point applied to both raw partial mattes: raw values at or above this become 1. When Matte In White <= Matte In Black the levels stage becomes a hard threshold at Matte In Black. |
| matte_out_black | float | 0 | 0..1 (0..1) | Output value mapped from black after input levels and gamma. |
| matte_out_white | float | 1 | 0..1 (0..1) | Output value mapped from white after input levels and gamma. |
| gamma | float | 1 | 0.1..10 (gamma) | Matte gamma applied after input levels (t^(1/gamma)); 1 is linear, values above 1 raise matte values, values below 1 lower them. NinoCut caps gamma to 0.1..10. |
| invert_matte | bool | false | bool | Inverts the combined final matte (1 - A*B). Partial A / Partial B views show the levels-corrected partials before combination and invert. |

## Presets

| Preset | Description |
| --- | --- |
| blue_screen | Blue-screen key: Key Color blue, Color A green, Color B black, in levels 0.05..0.85. |
| green_screen | Green-screen key: both partial mattes use green (product of two identical mattes gives a steeper falloff). |
| soft_edges | Wide soft matte for smoke, shadows or glass (in black 0.02, in white 1, gamma 1.5, out white 0.9). |
| more_accurate_green | Green key with Rec.709 luma-weighted Color Matching Accuracy. |
| matte_view | Show the combined final matte as opaque grayscale. |
| partial_a_view | Show corrected Matte Partial A (Color A matte). |
| partial_b_view | Show corrected Matte Partial B (Key Color matte). |
| invert_matte | Invert the combined matte (keeps the keyed background). |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/color_difference_key' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/color_difference_key' --json
```

License MIT. Original NinoCut DSL v3 implementation.
