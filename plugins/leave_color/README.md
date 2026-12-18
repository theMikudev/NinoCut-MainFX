# Leave Color

NinoCut MainFX effect `com.themikudev.mainfx.leave_color` (After Effects 27.0.1 -> Color Correction -> Leave Color, catalog `fx-native-leave-color`).

## After Effects reference

- **Function:** Leave Color desaturates all colors on a layer except colors similar to **Color To Leave**, creating a selective-color / "color splash" look. Selected colors stay visible; dissimilar areas become shades of gray.
- **Amount To Decolor** sets how much color is removed (100% makes dissimilar areas gray).
- **Tolerance** sets matching flexibility: 0% decolors all pixels except those that exactly match Color To Leave; 100% causes no color change.
- **Edge Softness** controls how smoothly color boundaries transition into gray.
- **Match Colors** chooses **Using RGB** (stricter matching that usually decolors more of the image) or **Using HSB** (matches by hue/saturation/brightness relationship, so dark, medium and light blue can all be left by choosing any shade of blue).
- Adobe documents 8-bpc operation and does not publish defaults, full numeric ranges, internal distance formulas or alpha/color-space details.

## NinoCut formula

Work is done on straight RGB `s` and target `t` (Color To Leave) in 0..1. Alpha is preserved and RGB is re-premultiplied.

### 1. Color distance `d` in 0..1

**Using RGB** (strict, includes luminance differences):

```text
d = sqrt(((sR - tR)^2 + (sG - tG)^2 + (sB - tB)^2) / 3)
```

**Using HSB**: convert straight RGB to HSV/HSB: `h = hue01(s)` in 0..1, `s_hsv = (max - min) / max` (0 if max = 0), `v = max`. Hue difference is measured circularly:

```text
dh = 2 * min(|h - ht|, 1 - |h - ht|)                  // 0..1, full hue circle
ch = clamp(2 * min(sat_s, sat_t), 0, 1)              // hue confidence, 0 if either color is gray
d  = 0.75 * ch * dh + 0.125 * |sat_s - sat_t| + 0.125 * |val_s - val_t|
```

Hue dominates (75%) and is scaled by chroma confidence; saturation and brightness differences each count only 12.5%. That is why dark, medium and light blue all match a chosen blue in HSB mode, while the same colors are far apart in RGB mode.

### 2. Match mask

```text
tol   = tolerance / 100
soft  = edge_softness / 100
outer = min(1, tol + soft * (1 - tol))
mask  = 1 - smoothstep(tol, outer, d)     if outer > tol
mask  = (d <= tol) ? 1 : 0                if soft = 0 (hard cutoff)
```

- `tolerance = 0`, `edge_softness = 0`: only `d = 0` (exact match) keeps color.
- `tolerance = 100`: `mask = 1` everywhere, so the image is unchanged.
- `edge_softness` widens the smoothstep falloff from `tol` to `outer`, feathering the transition.

### 3. Desaturation

```text
amt  = amount_to_decolor / 100
keep = 1 - amt * (1 - mask)              // 1 = keep original, 0 = full gray
Y    = 0.2126*R + 0.7152*G + 0.0722*B    // Rec.709 luminance
out_c = clamp(Y + (s_c - Y) * keep, 0, 1) * alpha
```

Matched pixels (`mask = 1`) keep their color; unmatched pixels move toward Rec.709 luminance gray by `amt`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| color_to_leave | color | "#ff0000" | color | Reference color to keep colored. |
| amount_to_decolor | float | 100 | 0..100 (percent) | How much color to remove from unmatched pixels. |
| tolerance | float | 25 | 0..100 (percent) | 0 = exact match only, 100 = no color change. |
| edge_softness | float | 10 | 0..100 (percent) | Softens the boundary between kept and gray areas. |
| match_colors | enum | "Using RGB" | Using RGB, Using HSB | Color space used for matching. |

## Presets

| Preset | Description | Values |
| --- | --- | --- |
| red_keep_rgb | Keeps reds, strict RGB matching. | #e53935, 100%, tol 15, soft 20, RGB |
| blue_keep_hsb | Keeps all blue shades. | #2f7df6, 100%, tol 12, soft 25, HSB |
| green_partial | Partial 70% desaturation keeping greens. | #34a853, 70%, tol 18, soft 30, HSB |
| amber_soft_keep | Keeps amber with a wide soft edge. | #f4a261, 100%, tol 8, soft 40, RGB |

## Defaults and differences from After Effects

- Adobe does not publish numeric defaults, parameter ranges, the matching distance formulas or the gray conversion. NinoCut defaults: Color To Leave `#ff0000`, Amount To Decolor 100%, Tolerance 25%, Edge Softness 10%, Match Colors "Using RGB".
- Tolerance 0..100% maps directly to the normalized distance 0..1; Edge Softness extends the falloff from `tol` to `min(1, tol + soft*(1-tol))`. This is a documented NinoCut model of the documented tolerance/softness behavior.
- RGB matching uses RMS Euclidean RGB distance (all channels equal weight, no luma weighting); HSB matching uses the hue-dominated weighted distance above. These are NinoCut reconstructions, not Adobe's unpublished formulas.
- Desaturation uses Rec.709 luminance gray; Adobe does not document its gray conversion. Alpha is preserved (After Effects docs do not describe alpha handling).
- After Effects lists Leave Color for 8-bpc only; NinoCut computes in floats and outputs RGBA8.

## Build and test

```powershell
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\leave_color' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\leave_color' --json
```

Built for NinoCut plugin SDK 1.5.1 (manifest `ninocut.plugin/v3`, DSL v3, ABI `ninocut.effect/v2`).

## License

MIT.
