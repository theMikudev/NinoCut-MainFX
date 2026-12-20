# MultiTone

NinoCut MainFX effect `com.themikudev.mainfx.universe_multitone` — clean-room remake of Maxon / Red Giant **Universe — MultiTone** (Universe | Stylize, catalog `fx-rg-universe-multitone`). Output: source-sized premultiplied `rgba8`.

Written only from the public research notes (`research/parts/redgiant_u05.md`); no Red Giant code, binaries or presets were used. The notes document the controls and their qualitative behavior but not formulas, ranges or most defaults; every formula, default, range and cap below is an explicit clean-room choice.

## Behavior

1. **Straight color.** Input is premultiplied RGBA8; straight color is recovered as `c = clamp(rgb / a, 0, 1)` (zero when `a <= 1e-5`).
2. **Luminance.** `L = 0.2126 R + 0.7152 G + 0.0722 B` (Rec.709) drives the tone mapping.
3. **Midpoint.** `t0 = clamp(L + (0.5 - midpoint/100) * 0.8, 0, 1)`. 50 is neutral; higher values favor Shadows, lower values favor Highlights.
4. **Contrast.** `factor = 2^((contrast - 50)/50 * 1.5)`; `t = clamp((t0 - 0.5) * factor + 0.5, 0, 1)`. 50 is neutral, lower values flatten, 90 gives strong separation, and the documented Zinnia value 14.30 flattens strongly.
5. **Palette.** Duotone mixes Shadow → Highlight by `t`. Tritone mixes Shadow → Midtone for `t <= 0.5` (`k = 2t`) and Midtone → Highlight for `t > 0.5` (`k = 2t - 1`).
6. **Alpha.** Source alpha is preserved and output RGB is multiplied by alpha (premultiplied). Transparent pixels output transparent black.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| color_scheme | enum | Duotone | Duotone, Tritone | Main | Two-color Shadow/Highlight or three-color Shadow/Midtone/Highlight mapping. |
| contrast | float | 50 | 0..100 (%) | Main | Separation of light and dark; 50 neutral. |
| midpoint | float | 50 | 0..100 (%) | Main | Balance between black and white points; 50 neutral. |
| highlight | color | #ffffff | color | Color | Highlight-range color. |
| midtone | color | #808080 | color | Color | Midtone-range color (Tritone only). |
| shadow | color | #000000 | color | Color | Shadow-range color. |

## Presets

| Preset | Description |
| --- | --- |
| `neutral_duotone` | Neutral black/white Duotone at Contrast 50, Midpoint 50. |
| `zinnia` | Warm Tritone using the documented Zinnia Contrast 14.30. |
| `red_white_blue` | Red/white/blue Tritone matching the documented comparison example. |
| `solarized_duotone` | Contrast 90 amber/deep-blue Duotone. |
| `cyanotype` | Cool pale-highlight / navy-shadow Duotone. |
| `sepia_vintage` | Soft sepia Tritone. |
| `neon_nights` | High-contrast magenta/violet Tritone. |
| `soft_pastel` | Low-contrast lavender/blush pastel Tritone. |

## Approximations and limits

- Documented: Color Scheme (Duotone/Tritone), Highlight/Midtone/Shadow swatches, Contrast and Midpoint effects, Zinnia preset example with Contrast 14.30, and the 12-preset bundle count (names not published except Zinnia).
- Clean-room: all defaults/ranges, luminance weighting, midpoint linear shift, contrast exponential curve and the linear piecewise palette interpolation. The original 12 preset names/looks are not documented; the 8 presets here are original and include the documented Zinnia contrast value and red/white/blue example.
- Alpha handling and color space are not documented by Maxon; this implementation preserves source alpha and operates on encoded RGBA8 values.
- Performance: single direct per-pixel shader, no loops, taps, passes or extra inputs; fully transparent pixels skip all math. Fuel use is constant per pixel and comfortably inside the NinoCut 1.8.0 budget at any resolution.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_multitone' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_multitone' --out 'D:\fx\ninocut-fx-test\wave2\universe_multitone\plugin.wasm' --json
```

License MIT. Original NinoCut DSL v3 implementation.
