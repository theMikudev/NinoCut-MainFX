# HalfTone

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_halftone`. Clean-room remake of the publicly documented Boris FX Sapphire 2027 **HalfTone** effect (AutoPaint & HalfTone category, plug-in identifier S_HalfTone). No vendor code was used; internal formulas are documented clean-room choices.

## Documented Sapphire behavior

- Produces a halftone rendition of the source with a black-and-white dot pattern.
- **Dots** (default Black): Black = dark dots on a bright background; White = bright dots on a dark background.
- **Dots Frequency** (default 50, >= 0): dot pattern frequency; higher gives finer dots, lower gives larger dots.
- **Dots Angle** (default 30 degrees, any): rotation of the overall dot pattern.
- **Dots Rel Width** (default 1, >= 0.01): relative dot/cell width; higher gives wider dots, lower gives taller ones.
- **Dots Sharpness** (default 4, >= 0): edge sharpness of the dots.
- **Dots Lighten** (default 0, any): lightens the resulting dot pattern.
- **Smooth Source** (default 0, >= 0): blurs the source before screening so dots become rounder and fine detail is reduced.
- **Color1** (default white): bright color; **Color0** (default black): dark color.
- **Dots Shift** (default [0, 0], any): horizontal/vertical translation of the dot pattern.
- **Opacity** (default Normal): All Opaque, Normal or As Premult.
- Optional **Mask** (Mask Use Luma/Alpha, Blur Mask default 0.05, Invert Mask): white shows the halftone, black shows the source.

## NinoCut clean-room math

- **Tone mapping.** Rec.709 luminance `L` drives circular dot coverage. Black mode uses `eff = clamp((1 - L) - Lighten, 0, 1)`; White mode uses `eff = clamp(L + Lighten, 0, 1)`. Thus Lighten always makes the result visually lighter (fewer dark dots or more bright dots).
- **Dot function.** In rotated cell-local coordinates `(fu, fv) in [-0.5, 0.5]`, normalised radius is `hypot(fu, fv) * 1.41421356` (0.707 at edge midpoints, 1 at corners). The dot mask is `1 - smoothstep(sqrt(eff) - aa, sqrt(eff) + aa, radius)`; dots touch at `eff = 0.5` and fill the cell at `eff = 1`. Edge half-width `aa = 0.008 + 0.30 / (1 + 3 * Sharpness)`. Coverage <= 0.0005 is an early-out to 0; coverage >= 0.9995 is 1.
- **Screen geometry.** Pitch = `max(min(width, height) / max(Frequency, 0.01), 1)` pixels, cell width = pitch * Rel Width, cell height = pitch. Pattern centre is the frame centre shifted by `Dots Shift * (width, height)`; coordinates rotate by Dots Angle and use `fract` for repeating cells.
- **Smooth Source.** Bounded 5-point cross Gaussian (centre 0.4, four neighbours at sigma*0.15) with `sigma = clamp(Smooth Source, 0, 100) * 0.5 * min(width, height)` pixels; disabled at 0 with no extra taps.
- **Colours and alpha.** Black mode = `mix(Color1, Color0, mask)`; White mode = `mix(Color0, Color1, mask)`. Normal unpremultiplies the source and preserves source alpha; All Opaque ignores alpha and outputs alpha 1; As Premult screens premultiplied RGB and outputs premultiplied RGBA. Final RGB is premultiplied.
- **Mask.** The mask pass converts the optional mask input to a matte (straight-RGB Rec.709 luma or alpha) and blurs it with a 5-point cross Gaussian with sigma = Blur Mask pixels. Result = `mix(source, halftone, matte)`. Use Mask Input off or a missing mask yields matte 1 (effect everywhere); Invert Mask flips the matte.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| dots | enum | "Black" | Black, White | Dot polarity / background model. |
| dots_frequency | float | 50 | 0..500 | Dot pattern frequency. |
| dots_angle | float | 30 | -360..360 | Pattern rotation in degrees. |
| dots_rel_width | float | 1 | 0.01..8 | Wider (>1) or taller (<1) dots. |
| dots_sharpness | float | 4 | 0..100 | Dot edge sharpness. |
| dots_lighten | float | 0 | -2..2 | Lightens the pattern. |
| smooth_source | float | 0 | 0..100 | 5-tap source pre-blur (frame fraction). |
| color1 | color | #ffffff | color | Bright color. |
| color0 | color | #000000 | color | Dark color. |
| dots_shift | vec2 | [0, 0] | any | Pattern shift in frame fractions. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity handling. |
| use_mask / mask_use / blur_mask / invert_mask | bool/enum/float/bool | off / Luma / 0.05 / off | sigma 0..100 px | Optional mask input controls. |

## Presets

`newsprint_bw`, `white_chalk_dots`, `coarse_comic`, `fine_engraving`, `soft_news`, `high_contrast`.

## Clean-room approximations and fuel

- Sapphire's real screening filter, elliptical dot growth and anti-aliasing kernel are undocumented. NinoCut uses one analytic circular dot test per pixel on a rotated square-tiled grid, with normalised radius `sqrt(eff)` and an analytic smoothstep edge.
- Frequency is interpreted as cells across the short side; Rel Width scales cell width. Dots Lighten is a signed coverage offset whose sign depends on dot polarity.
- Taps: 1 mask pass (0 taps when disabled; 5 mask taps only when enabled and supplied) + optional 5-tap Smooth Source cross. Default settings sample no extra source taps. Fuel stays far below SDK 1.8.0 budgets.
- Inputs: implicit `source`; optional `mask` (matte role). Output: premultiplied RGBA8, same dimensions.
