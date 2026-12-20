# HalfToneColor

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_halftonecolor`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **HalfToneColor** effect (AutoPaint & HalfTone category, plug-in identifier S_HalfToneColor). No vendor code was used; internal formulas are documented clean-room choices.

## Documented Sapphire behavior

- Creates a version of the source using a colored dot pattern.
- **Dots Color** (default CMY): CMY uses cyan, magenta and yellow dots on a white background; RGB uses red, green and blue dots on a black background.
- **Dots Frequency** (default 50, >= 0), **Dots Angle** (default 30, any), **Dots Rel Width** (default 1, >= 0.01), **Dots Sharpness** (default 4, >= 0): shared dot-grid geometry and edge sharpness.
- **Dots Lighten** (default 0, any): lightens the resulting dot pattern.
- **Smooth Source** (default 0, >= 0): blurs the source so dots become more consistently round.
- **Saturation** (default 1, -2..10): scales colour saturation before screening; 0 is monochrome.
- **Dots Shift** (default [0, 0]) moves the whole pattern; **Shift Red** (default [0, 0.5]), **Shift Green** (default [0, 0]), **Shift Blue** (default [0, -0.5]) offset the individual colour plates.
- **Opacity** (default Normal): All Opaque, Normal or As Premult.
- Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask).

## NinoCut clean-room math

- **Source preparation.** Source colour is unpremultiplied in Normal mode (or treated as straight in All Opaque / As Premult). Saturation is applied around Rec.709 luminance. Smooth Source is a bounded 5-point cross Gaussian (centre 0.4, four neighbours at sigma*0.15) with `sigma = clamp(Smooth Source, 0, 100) * 0.5 * min(width, height)` px; disabled at 0.
- **Grid and plates.** Pitch = `max(min(width, height) / max(Frequency, 0.01), 1)` px; cell width = pitch * Rel Width, cell height = pitch. The pattern is rotated by Dots Angle, centred on the frame centre shifted by `Dots Shift * (width, height)`, and each colour plate adds its `Shift Red/Green/Blue` vector in cell units before `fract`.
- **Dot function.** Normalised radius = `hypot(fu, fv) * 1.41421356` in cell-local coordinates. Mask = `1 - smoothstep(sqrt(eff) - aa, sqrt(eff) + aa, radius)` with edge half-width `aa = 0.008 + 0.30/(1 + 3*Sharpness)`; coverage <= 0.0005 is 0 and >= 0.9995 is 1.
- **CMY screening.** Ink coverage per plate is `effC = clamp((1 - R) - Lighten, 0, 1)`, `effM = clamp((1 - G) - Lighten, 0, 1)`, `effY = clamp((1 - B) - Lighten, 0, 1)`. Pure cyan ink suppresses red, magenta suppresses green and yellow suppresses blue: output = `(1 - maskC, 1 - maskM, 1 - maskY)` (white paper when masks are 0). This matches the documented CMY-to-RGB inversion.
- **RGB screening.** Light coverage per plate is `effR = clamp(R + Lighten, 0, 1)`, `effG = clamp(G + Lighten, 0, 1)`, `effB = clamp(B + Lighten, 0, 1)`; output = `(maskR, maskG, maskB)` on black. Dots Lighten therefore lightens both models (less ink in CMY, more light in RGB).
- **Alpha and mask.** Normal preserves source alpha; All Opaque outputs alpha 1; As Premult screens premultiplied RGB and outputs premultiplied RGBA. Matte blend = `mix(source, screened, matte)`; missing mask / Use Mask Input off gives matte 1; Invert Mask flips it.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| dots_color | enum | "CMY" | CMY, RGB | Colour dot model. |
| dots_frequency | float | 50 | 0..500 | Dot pattern frequency. |
| dots_angle | float | 30 | -360..360 | Grid rotation in degrees. |
| dots_rel_width | float | 1 | 0.01..8 | Wider (>1) or taller (<1) cells. |
| dots_sharpness | float | 4 | 0..100 | Dot edge sharpness. |
| dots_lighten | float | 0 | -2..2 | Lightens the pattern. |
| smooth_source | float | 0 | 0..100 | 5-tap source pre-blur (frame fraction). |
| saturation | float | 1 | -2..10 | Saturation around Rec.709 luma. |
| dots_shift | vec2 | [0, 0] | frame fractions | Whole-pattern translation. |
| shift_red / shift_green / shift_blue | vec2 | [0,0.5] / [0,0] / [0,-0.5] | cell units | Per-plate offsets. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity handling. |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | sigma 0..100 px | Optional mask input controls. |

## Presets

`cmy_default`, `rgb_light_dots`, `fine_cmy`, `pop_rosette`, `soft_pastel`, `rgb_mono_screen`.

## Clean-room approximations and fuel

- Sapphire's real color screening and plate-angle calculation are undocumented. NinoCut screens three independent dots on one shared rotated grid with per-plate cell offsets and pure subtractive CMY / additive RGB combination, not a physical CMYK press model.
- Frequency = cells across the short side; Rel Width scales cell width. Dots Lighten reduces CMY ink coverage and increases RGB light coverage.
- Taps: 1 mask pass (0 taps unless enabled and supplied; 5 mask taps when active) + optional 5-tap Smooth Source. Defaults sample no extra source taps. Three analytic dot evaluations per pixel; well inside SDK 1.8.0 fuel limits.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
