# GlowOrthicon

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_gloworthicon` (catalog `fx-sapphire-gloworthicon`, vendor Boris FX Sapphire 2027, category Glow Effects, plug-in id `S_GlowOrthicon`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied or consulted; all internal formulas are clean-room definitions documented below and in `SKILL.md`.

## Behaviour





## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| darkness | float | 1 | 0..8 | Scales the amount of darkening: darkening amount dk = clamp(D * Darkness * (1 - protection), 0, 1), where D is the blurred bright-area density. Set to 0 to pass the Source through unchanged. Default 1; documented range 0 or greater, clean-room cap 8. |
| color | color | #000000 | color | Scales the color of the dark glow layer (layer color = average bright source color * Color): black (default) produces a neutral dark halo purely darkening the image; non-black values tint the halo. Default rgb [0 0 0]. |
| threshold | float | 0.7 | 0..4 | Darkening occurs around locations in the source clip brighter than this value: weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1). 0.9 causes dark glows from only the brightest spots; 0 for every non-black area. Default 0.7; documented range 0 or greater, clean-room cap 4. |
| color | color | #000000 | color | Raises the threshold on a specific color and thereby reduces glows on source areas containing it: local threshold te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)). Default rgb [0 0 0] (no effect). |
| darks_width | float | 0.224 | 0..4 | Scales the dark glow distance. Clean-room: 5-tap Gaussian tap spacing = 0.25 * Darks Width * Width X/Y * max(width, height) px. Default 0.224; documented range 0 or greater, clean-room cap 4. |
| protect_width | float | 0.1 | 0..4 | Distance around bright areas protected from darkening. Clean-room: 5-tap Gaussian tap spacing = 0.25 * Protect Width * Width X/Y * max(width, height) px whose result P is the protected fraction. Should normally be less than Darks Width. Default 0.1; documented range 0 or greater, clean-room cap 4. |
| protect_amount | float | 1 | 0..8 | Amount that bright areas are protected from darkening: protected fraction = clamp(P * Protect Amount, 0, 1), darkening is multiplied by (1 - protected fraction). 0 disables protection. Default 1; documented range 0 or greater, clean-room cap 8. |
| width_x | float | 1 | 0..8 | Scales the horizontal glow width; tap spacing is multiplied by Width X. Set to 0 for vertical-only glow. Default 1; documented range 0 or greater, clean-room cap 8. |
| width_y | float | 1 | 0..8 | Scales the vertical glow width; tap spacing is multiplied by Width Y. Set to 0 for horizontal-only glow. Default 1; documented range 0 or greater, clean-room cap 8. |
| subpixel | bool | true | bool | When on (default), tap offsets use continuous sub-pixel positions for smoother animation of the width parameters; when off, tap offsets are rounded to whole pixels. |
| glow_from_alpha | float | 0 | 0..1 | 0 generates glows from source RGB brightness and colors; 1 generates them from the source alpha channel instead (neutral glow color, no source color picked up, typically brighter); intermediate values interpolate weight and color. Default 0. |
| glow_under_source | float | 0 | 0..1 | 0 combines the glow over the Source-over-Background base; 1 composites the Source over the glow (combined with Background when supplied, or over transparent black); intermediate values blend both layer orders. Default 0. |
| source_opacity | float | 1 | 0..1 | Scales the opacity of the Source input when combined with the glows; does not affect glow generation. Default 1. |
| bg_brightness | float | 1 | 0..8 | Scales the brightness of the optional Background input clip. Default 1; documented range 0 or greater, clean-room cap 8. |
| show | enum | Result | Result, Threshold | Result shows the final composite of glow, Source and Background; Threshold shows the unblurred thresholded emission image used to generate the glow (RGB = glow color * weight, opaque). Default Result. |
| invert_matte | bool | false | bool | Inverts the optional Matte input (1 - m per channel) so glows are scaled where the matte is black. No effect unless a matte input is supplied. Default off. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity handling: All Opaque treats Source/Background as opaque and forces output alpha 1; Normal unpremultiplies inputs and processes alpha normally; As Premult uses stored premultiplied RGB and keeps the premultiplied result. Default Normal. |
| show_darks_width | bool | true | bool | Documented host on-screen width widget toggle for Darks Width (AE/Premiere only). Kept for parameter parity; it has no visual effect in NinoCut. |

Animatable: darkness, color, threshold, color, darks_width, protect_width, protect_amount, width_x, width_y, glow_from_alpha, glow_under_source, source_opacity, bg_brightness. Boolean, enum and integer controls are not animatable (bools/enums are step-valued; integer counts are fixed settings).

## Inputs

- **background** (optional, `--effect-input background=<png>`): Background clip combined with the glows through Bg Brightness. When omitted, the result is computed over transparent black (Source only); the documented "Source is also used as the Background" fallback is approximated by the glow-over-base path.
- **matte** (optional, `--effect-input matte=<png>`): RGB (clamped 0..1) scales the source glow colors before glow generation; a monochrome matte selects glow areas, a color matte tints them. Invert Matte flips it (1 - m).

## Presets

- `documented_defaults`: Documented Sapphire defaults: Darkness 1, Color black, Threshold 0.7, Darks Width 0.224, Protect Width 0.1, Protect Amount 1, Width X/Y 1, Subpixel on.
- `soft_vignette`: Softer, wider darkening with a larger protected zone.
- `hard_halo`: Strong dark halo around the brightest spots with stronger protection.
- `wide_anamorphic`: Horizontally stretched dark glow.
- `warm_dark_glow`: Warm tinted orthicon layer instead of pure black.
- `source_tinted`: Dark glow layer tinted with the average bright source color.
- `under_source`: Dark halo placed under the Source with the optional background (supply --effect-input background=...).
- `threshold_preview`: Shows the thresholded bright-area map instead of the composite.

## Cost, fuel and limits

- 6 of 8 pass units: go_prep + go_dh + go_dv (RGBA 5-tap blur, 20 bilinear reads each) + go_ph + go_pv (scalar 5-tap blur, 5 reads each) + final shader (4 blur reads + 1 protect read + optional background RGBA). Spacing < 0.01 px copies the centre tap with 1 read.
- No noise, no loops beyond the fixed 5-tap kernels; per-pixel work is constant and independent of Darks Width / Protect Width (they only move tap coordinates).
- NinoCut 1.8.0 budget model: 200,000,000 + 1024 fuel per source pixel, clamped at 2,000,000,000. Not render-measured in this authoring pass (no CLI renders were run); parent validates fuel at small sizes (the four blur passes dominate the per-pixel cost, so verify at small and medium sizes).
- Clean-room approximations: the orthicon model (blurred bright-emission density D, inner protection field P at Protect Width, darkening dk = D * Darkness * (1 - clamp(P * Protect Amount, 0, 1)), dark layer color = average bright color * Color premultiplied by dk), threshold weight, tap spacing 0.25 * width * max(w,h) px and layer compositing are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, host screen widget (Show Darks Width, inert) and preset browser are not implemented.
