# Change to Color

NinoCut MainFX effect `com.themikudev.mainfx.change_to_color` (After Effects 27.0.1 Color Correction, catalog `fx-native-change-to-color`; formerly Change Color HLS).

## After Effects reference
Change to Color changes a selected color in an image to another color using hue, lightness and saturation (HLS) values while leaving other colors unaffected. It offers per-channel tolerance sliders for exact matching (Hue, Lightness, Saturation), exact RGB selection of the target color, and a grayscale correction matte view.

Adobe documents: **From** (center of the color range to change), **To** (color matched pixels are changed to; keyframable), **Change** (which channels the effect affects; options not enumerated in the consulted source), **Change By** = `To Color` (affected pixels changed directly to the target color) or `Transforming To Color` (affected pixel values transformed toward the target using HLS interpolation, amount depending on how close the pixel is to From), **Tolerance** (expands to Hue, Lightness and Saturation sliders for how much colors can differ from From), **Softness** (feather for the edges of the correction matte), and **View Correction Matte** (on/off; white areas changed most, dark areas least). Defaults, numeric bounds and internal formulas are not documented. The effect is listed for 8/16-bpc only in Adobe's docs.

## NinoCut formulas
Work is on straight RGB; alpha is preserved and RGB is re-premultiplied for the RGBA8 output.

### HLS conversion and distances
- Source pixel `s`, From color `f` and To color `t` are converted to HSL with hue `h` in 0..1 (degrees/360, achromatic = 0), lightness `l` and saturation `s` in 0..1.
- Distances: hue `dh = 2*min(|h_s - h_f|, 1 - |h_s - h_f|)` (circular, 0..1); lightness `dl = |l_s - l_f|`; saturation `ds = |s_s - s_f|`.

### Matching mask
For each channel `c` in {hue, lightness, saturation} with `tol_c = tolerance_c/100` and `soft = softness/100`: `outer_c = min(1, tol_c + soft*(1 - tol_c))`. Weight is `1 - smoothstep(tol_c, outer_c, d_c)` when `outer_c > tol_c`, otherwise a hard cutoff `d_c <= tol_c ? 1 : 0`. The pixel mask is `mask = min(w_h, w_l, w_s)` (a pixel matches fully only when all three differences lie inside their tolerance; it fades to 0 as any difference approaches its outer edge).

### Changing colors
Let `m = change_percent/100` and `k = mask * m`.
- **Change By = To Color**: `k` stays as computed (full change inside the tolerance core, feathered by softness).
- **Change By = Transforming To Color**: closeness `dn = clamp(max(dh/outer_h, dl/outer_l, ds/outer_s), 0, 1)`; `k = mask * m * (1 - dn)`, so a pixel identical to From gets the full transform while pixels near the tolerance edge get almost none.
- **Change** selects the attributes that move toward To: `Hue` (hue only), `Saturation` (saturation only), `Lightness` (lightness only), `Hue & Lightness`, `Hue & Saturation`. Unselected attributes stay at the pixel's own HLS values.
- HLS interpolation: `h' = mod(h_s + k * shortest_offset(h_t - h_s), 1)` (shortest circular path in -0.5..0.5); `s' = clamp(s_s + k*(s_t - s_s), 0, 1)`; `l' = clamp(l_s + k*(l_t - l_s), 0, 1)` when those attributes are selected, otherwise kept. `(h', s', l')` is converted back to RGB. `change_percent = 0` is an exact identity.
- Because From = To yields zero offsets, and Change HLS only moves selected attributes, pixels outside the mask (mask = 0) are unchanged.

### View Correction Matte
When `view_correction_matte` is on, output RGB is `mask * alpha` on all three channels (the tolerance/softness mask, not scaled by Change Percent) with alpha preserved: white = changed most, black = unchanged.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| from_color | color | "#ff0000" | color | Center of the color range to change. |
| to_color | color | "#0000ff" | color | Target color matched pixels are changed toward. |
| change | enum | "Hue" | Hue, Saturation, Lightness, Hue & Lightness, Hue & Saturation | Which HLS attribute(s) of matched pixels are changed toward the To color. |
| change_by | enum | "To Color" | To Color, Transforming To Color | To Color replaces the selected channels directly with the To color channels; Transforming To Color interpolates toward To in HLS weighted by closeness to the From color. |
| change_percent | float | 100 | 0..100 (percent) | Overall strength of the change: scales the per-pixel HLS interpolation amount; 0 = identity. |
| view_correction_matte | bool | false | bool | When on, shows the grayscale correction matte (white = changed most, black = unchanged) instead of the corrected layer, preserving alpha. |
| hue_tolerance | float | 25 | 0..100 (percent) | Fully matched circular hue difference around From (0..100% of the hue wheel distance). |
| lightness_tolerance | float | 20 | 0..100 (percent) | Fully matched HSL lightness difference around From. |
| saturation_tolerance | float | 20 | 0..100 (percent) | Fully matched HSL saturation difference around From. |
| softness | float | 20 | 0..100 (percent) | Feathers each tolerance edge: weight falls from 1 at the tolerance to 0 at tolerance + softness*(1-tolerance). |

## Presets
| Preset | Description |
| --- | --- |
| red_to_green_hue | State colors: red hue becomes green hue (To Color, Hue only). |
| green_to_yellow_hls | Light green toward yellow via Hue & Lightness using Transforming To Color. |
| red_to_gray_saturation | Removes saturation from reds (Change Saturation, To Color with a gray target). |
| sky_lighten | Lightens blue hues toward a brighter blue (Change Lightness, Transforming To Color). |
| orange_to_crimson_hs | Hue & Saturation shift from orange toward crimson (To Color). |
| half_change | Green to yellow Hue & Lightness at 50% Change Percent. |
| matte_view | Shows the correction matte for red hues instead of the corrected layer. |

## Notes and limits
- `Change` option list (Hue, Saturation, Lightness, Hue & Lightness, Hue & Saturation) and `Change Percent` follow the NinoCut task specification; Adobe's full Change enumeration is not documented in the consulted sources.
- NinoCut defaults (Adobe defaults are undocumented): From `#ff0000`, To `#0000ff`, Change Hue, Change By To Color, Change Percent 100, Hue/Lightness/Saturation tolerances 25/20/20%, Softness 20%, matte view off.
- Matching is done in HSL space; Chroma/RGB-space matching is available in the separate `change_color` plugin.
- Single pass, no loops or inputs; fuel cost is small and constant per pixel.

## Build

~~~pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/change_to_color' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/change_to_color' --json
~~~

License MIT. Original NinoCut DSL v3 implementation.
