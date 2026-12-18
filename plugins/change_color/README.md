# Change Color

NinoCut MainFX effect `com.themikudev.mainfx.change_color` (After Effects 27.0.1 -> Color Correction -> Change Color, catalog `fx-native-change-color`).

## After Effects reference

- **Function:** Change Color adjusts the **hue**, **lightness** and **saturation** of a range of colors in an image. A central color and matching controls define which colors are affected; a grayscale color correction mask can be viewed to see where the layer will be changed.
- **View:** `Corrected Layer` shows the effect result; `Color Correction Mask` shows a grayscale matte where white areas are changed the most and dark areas the least.
- **Hue Transform** (degrees), **Lightness Transform** (positive brightens matched pixels, negative darkens), **Saturation Transform** (positive increases saturation toward pure color, negative decreases toward gray).
- **Color To Change:** center of the matched color range.
- **Matching Tolerance:** how much colors can differ from Color To Change and still be matched (wider includes more colors). **Matching Softness:** how much unmatched pixels are affected in proportion to their similarity to Color To Change.
- **Match Colors:** `RGB` compares colors in an RGB color space; `Hue` compares hues while ignoring saturation and brightness (bright red and light pink match); `Chroma` compares the two chrominance components while ignoring luminance.
- **Invert Color Correction Mask** inverts which colors are affected.
- Adobe does not publish defaults, numeric bounds or the internal formulas, and its two pages disagree on bit depth (8/16-bpc vs. 8/16/32-bpc). This plugin is distinct from After Effects' "Change to Color" (formerly Change Color HLS).

## NinoCut formula

All work is on straight (unpremultiplied) RGB `s` and target `t` (Color To Change) in 0..1; alpha is preserved and RGB is re-premultiplied.

### 1. Matching distance `d` (0..1)

- **RGB:** `d = sqrt(((sR-tR)^2 + (sG-tG)^2 + (sB-tB)^2) / 3)`.
- **Hue:** convert both colors to HSV hue `h` in 0..1 (achromatic colors use hue 0). Circular hue distance: `d = 2 * min(|h - ht|, 1 - |h - ht|)`. Saturation and brightness are ignored, so bright red and light pink both match red.
- **Chroma:** Rec.709 full-range chrominance `Cb = (B - Y)/1.8556`, `Cr = (R - Y)/1.5748` with `Y = 0.2126R + 0.7152G + 0.0722B`. `d = clamp(hypot(Cb - Cbt, Cr - Crt) / sqrt(2), 0, 1)`; luminance is ignored.

### 2. Mask

```text
tol   = matching_tolerance / 100
soft  = matching_softness / 100
outer = min(1, tol + soft * (1 - tol))
mask  = 1 - smoothstep(tol, outer, d)     if outer > tol
mask  = (d <= tol) ? 1 : 0                if soft = 0 (hard cutoff)
mask  = 1 - mask                          if invert_color_correction_mask
```

Tolerance defines the fully-affected core; softness feathers the mask from 1 at `tol` down to 0 at `outer` in proportion to similarity.

### 3. HLS transform and blend

Convert `s` to HSL (`h, s_hsl, l` all 0..1):

```text
h' = mod(h + hue_transform/360, 1)
s' = clamp(s_hsl * (1 + saturation_transform/100), 0, 1)
l' = clamp(l + (lt/100) * (lt >= 0 ? 1 - l : l), 0, 1)      where lt = lightness_transform
```

Converting `(h', s', l')` back to RGB gives `rgb_t`. Output for `Corrected Layer`:

```text
out_c = clamp(mix(s_c, rgb_t_c, mask), 0, 1) * alpha
```

Defaults (matches only red, but transforms 0) are identity for every pixel because `rgb_t = s`.

### 4. Color Correction Mask view

In `Color Correction Mask` view, RGB is `mask * alpha` for all three channels with alpha preserved: white = changed most, black = unchanged, and inverted when Invert Color Correction Mask is on. The mask is shown as an opaque gray matte within the layer's alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Corrected Layer" | Corrected Layer, Color Correction Mask | Output view. |
| hue_transform | float | 0 | -360..360 (degrees) | Hue shift for matched pixels. |
| lightness_transform | float | 0 | -100..100 (percent) | Lightness adjustment for matched pixels. |
| saturation_transform | float | 0 | -100..100 (percent) | Saturation adjustment for matched pixels; -100 = gray, +100 doubles HSL saturation (clamped). |
| color_to_change | color | "#ff0000" | color | Center color of the matched range. |
| matching_tolerance | float | 30 | 0..100 (percent) | Fully-matched distance radius. |
| matching_softness | float | 20 | 0..100 (percent) | Falloff band beyond tolerance. |
| match_colors | enum | "RGB" | RGB, Hue, Chroma | Matching color space. |
| invert_color_correction_mask | bool | false | bool | Inverts the affected region. |

## Presets

| Preset | Description | Values |
| --- | --- | --- |
| red_to_blue | Red hues to blue | #ff0000, hue +220, tol 25, soft 20, RGB |
| blues_to_cyan | Blues to cyan, brighter | #1e88e5, hue +45, light +10, sat +5, tol 18, soft 25, Chroma |
| desaturate_greens | Greens to gray | #43a047, sat -100, tol 20, soft 20, Hue |
| warm_shift_skin | Warmer/brighter skin tones | #e0a080, hue -12, light +15, sat +10, tol 30, soft 30, RGB |
| mask_view | Mask matte for green hues | Color Correction Mask, #2e7d32, tol 20, soft 40, Hue |

## Defaults and differences from After Effects

- Adobe does not publish defaults, ranges or formulas. NinoCut defaults: View `Corrected Layer`, transforms 0, Color To Change `#ff0000`, Matching Tolerance 30%, Matching Softness 20%, Match Colors `RGB`, invert off.
- Distance definitions (RMS RGB distance, circular HSV hue distance, normalized Rec.709 Cb/Cr distance) and the tolerance/softness mask are documented NinoCut reconstructions of the described behavior, not Adobe's unpublished math.
- The HSL transform uses NinoCut's consistent HSL convention shared with Color Balance (HLS) and Hue/Saturation: saturation scales by `1 + sat/100`, lightness moves toward 0 or 1 by `light/100`. Positive saturation therefore moves toward pure color and clamps at 1; -100 gives gray.
- Saturation Transform and Lightness Transform ranges are -100..100%. Hue Transform is -360..360 degrees.
- Alpha is preserved; the mask view writes `mask * alpha` RGB with unchanged alpha.
- After Effects' pages disagree on 32-bpc support; NinoCut computes in normalized floats and outputs RGBA8.

## Build and test

```powershell
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\change_color' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\change_color' --json
```

Built for NinoCut plugin SDK 1.5.1 (manifest `ninocut.plugin/v3`, DSL v3, ABI `ninocut.effect/v2`).

## License

MIT.
