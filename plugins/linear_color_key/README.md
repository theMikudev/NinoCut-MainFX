# Linear Color Key

NinoCut MainFX effect `com.themikudev.mainfx.linear_color_key` (After Effects 27.0.1 Keying, catalog `fx-native-linear-color-key`).

Linear Color Key creates transparency across an image by comparing each pixel with a single **Key Color**. Pixels that closely match become transparent, less closely matching pixels become partially transparent along a linear ramp, and non-matching pixels stay opaque. **Match Colors** selects RGB, Hue or Chroma matching; **Matching Tolerance** (0..100) sets the matching radius (0 = all opaque, 100 = all transparent); **Matching Softness** tapers the tolerance edge. **Key Operation** switches between Key Colors (key out the selected color) and Keep Colors (keep only the keyed range, e.g. to restore a color removed by an earlier instance). **View** selects Final Output, Source Only or Matte Only.

## After Effects reference
After Effects 27.0.1 -> Keying -> Linear Color Key (catalog `fx-native-linear-color-key`). Adobe documents View (Final Output, Source Only, Matte Only), Key Operation (Key Colors, Keep Colors), Match Colors (RGB documented; hue and chroma information also described), Key Color (swatch and eyedroppers), Plus/Minus eyedroppers, Matching Tolerance (0..100; 0 makes the entire image opaque, 100 makes the entire image transparent; also adjusted by Plus/Minus) and Matching Softness (percent; values under 20% typically give the best results). Adobe does not publish numeric defaults or exact matching formulas. The effect supports 8/16/32-bpc and multi-frame rendering.

## NinoCut implementation and formulas
- **Single key color**: NinoCut exposes one `key_color` color parameter. The AE multi-color Plus/Minus eyedropper list is **not** implemented; use one key color per instance and chain instances if needed.
- Straight source RGB = premultiplied RGB divided by alpha (0 when alpha is 0), clamped 0..1. Key RGB is the key_color parameter.
- Distance `d` in 0..1:
  - **RGB**: `sqrt((sr-kr)^2 + (sg-kg)^2 + (sb-kb)^2) / sqrt(3)`.
  - **Hue**: HSV hue of source and key (0..1); `hue_diff = min(|hs-hk|, 1-|hs-hk|)`; `d = 2 * hue_diff` (0..1 full-circle hue distance; achromatic pixels report hue 0).
  - **Chroma**: `d = |(max(sr,sg,sb) - min(sr,sg,sb)) - (max(kr,kg,kb) - min(kr,kg,kb))|` (difference in max-minus-min chroma amplitude, 0..1).
- Let `T = matching_tolerance / 100` and `S = matching_softness / 100`: `T <= 0` gives keep matte 1 (opaque); `T >= 1` gives keep matte 0 (transparent); `S <= 0` is a hard threshold (matte 0 when d <= T, else 1); otherwise keep matte = `clamp((d - T) / (S * (1 - T)), 0, 1)` (linear ramp from T to T + S*(1-T)).
- **Key Operation**: Key Colors uses `out_m = keep_matte`; Keep Colors uses `out_m = 1 - keep_matte` (preserves the keyed range instead of removing it).
- **View**: Final Output outputs straight RGB premultiplied by `out_m * source_alpha` (alpha becomes `out_m * source_alpha`); Source Only returns the untouched source; Matte Only outputs opaque grayscale `(out_m, out_m, out_m, 1)` (white = opaque).
- **NinoCut defaults** (Adobe does not document them): View Final Output, Key Operation Key Colors, Match Colors RGB, Key Color #00ff00, Matching Tolerance 25, Matching Softness 10. Output is RGBA8, same dimensions, no extra inputs, single rgba32f matte pass (O(1) samples per pixel).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Final Output" | Final Output, Source Only, Matte Only | Final Output shows the keyed result; Source Only shows the untouched source; Matte Only shows the resulting default matte as opaque grayscale. |
| key_operation | enum | "Key Colors" | Key Colors, Keep Colors | Key Colors keys out (makes transparent) pixels matching Key Color; Keep Colors does the inverse, keeping only the keyed range (used to restore a color keyed out by an earlier instance). |
| match_colors | enum | "RGB" | RGB, Hue, Chroma | Color information used for matching: RGB distance, hue angle difference, or chroma (max-min channel) difference. |
| key_color | color | "#00ff00" | color | Single key color to match. NinoCut supports one key color parameter; the AE Plus/Minus eyedropper multi-color list is not available. |
| matching_tolerance | float | 25 | 0..100 (percent) | Distance threshold (0..100%). 0 makes the entire image opaque; 100 makes the entire image transparent. Values inside the tolerance are fully transparent for Key Colors. |
| matching_softness | float | 10 | 0..100 (percent) | Softens the tolerance edge with a linear ramp of width softness/100 * (1 - tolerance). Values under 20 typically give the best results. |

## Presets

| Preset | Description |
| --- | --- |
| green_screen | Typical green-screen key in RGB space. |
| blue_screen | Typical blue-screen key in RGB space. |
| hue_key | Hue-based green key. |
| chroma_key | Chroma-based green key. |
| keep_colors | Keep only the keyed color range (inverse of Key Colors). |
| matte_only | Show the resulting key matte as opaque grayscale. |
| source_only | Preview the untouched source while keeping the key settings. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/linear_color_key' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/linear_color_key' --json
```

License MIT. Original NinoCut DSL v3 implementation.
