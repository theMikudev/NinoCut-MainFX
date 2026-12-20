# GlowRings

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_glowrings` (catalog `fx-sapphire-glowrings`, vendor Boris FX Sapphire 2027, category Glow Effects, plug-in id `S_GlowRings`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied or consulted; all internal formulas are clean-room definitions documented below and in `SKILL.md`.

## Behaviour





## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 1 | 0..8 | Scales the brightness of the glows. Default 1; documented range 0 or greater, clean-room cap 8. |
| color | color | #ffffff | color | Scales the color of the glows; colors and brightness are also affected by the Source and Matte inputs. Default rgb [1 1 1]. |
| threshold | float | 0 | 0..4 | Glows are generated from locations in the source clip brighter than this value: weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1). 0 glows at every non-black area proportionally to brightness (default); 0.9 only at the brightest spots. Default 0; documented range 0 or greater, clean-room cap 4. |
| color | color | #000000 | color | Raises the threshold on a specific color and thereby reduces glows on source areas containing it: local threshold te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)). Default rgb [0 0 0] (no effect). |
| glow_width | float | 0.4 | 0..4 | Scales the glow distance. Clean-room: per-channel 5-tap ring-kernel tap spacing = 0.25 * Glow Width * Width X/Y * Width Red/Green/Blue * max(width, height) px. Zero width still enhances bright areas (no spread). Default 0.4; documented range 0 or greater, clean-room cap 4. |
| width_x | float | 1 | 0..8 | Scales the horizontal glow width; tap spacing is multiplied by Width X. Set to 0 for vertical-only glow. Default 1; documented range 0 or greater, clean-room cap 8. |
| width_y | float | 1 | 0..8 | Scales the vertical glow width; tap spacing is multiplied by Width Y. Set to 0 for horizontal-only glow. Default 1; documented range 0 or greater, clean-room cap 8. |
| width_red | float | 0.5 | 0..8 | Scales the red ring distance. If equal to Width Green/Blue the rings match the source color; unequal values make the ring colors separate with distance. Default 0.5; cap 8. |
| width_green | float | 0.75 | 0..8 | Scales the green ring distance. Default 0.75; cap 8. |
| width_blue | float | 1 | 0..8 | Scales the blue ring distance. Default 1; cap 8. |
| subpixel | bool | true | bool | When on (default), tap offsets use continuous sub-pixel positions for smoother animation of the width parameters; when off, tap offsets are rounded to whole pixels. |
| thickness_red | float | 0.5 | 0..1 | Scales the thickness of the red ring region: center tap weight = (1 - Thickness Red) / (1.4837319 + 1 - Thickness Red); outer taps use exp(-0.5 k^2) / (1.4837319 + 1 - Thickness Red). 0 = filled Gaussian, 1 = hollow ring. Default 0.5. |
| thickness_green | float | 0.5 | 0..1 | Scales the thickness of the green ring region (see Thickness Red). Default 0.5. |
| thickness_blue | float | 0.5 | 0..1 | Scales the thickness of the blue ring region (see Thickness Red). Default 0.5. |
| show | enum | Result | Result, Threshold | Result shows the final composite of glow, Source and Background; Threshold shows the unblurred thresholded emission image used to generate the glow (RGB = glow color * weight, opaque). Default Result. |
| combine | enum | Screen | Mult, Add, Screen, Difference, Overlay | How the glow is combined with the Source/Background base (no effect where Light Background = 1): Mult base*glow; Add base+glow; Screen base+glow-base*glow; Difference /base-glow/; Overlay overlay(base, glow). Default Screen. |
| affect_alpha | float | 1 | 0..8 | Scales how much glow opacity enters the output alpha: glow alpha ga = clamp(max(glowR, glowG, glowB) * Affect Alpha, 0, 1), combined over the base alpha. Default 1; documented range 0 or greater, clean-room cap 8. |
| glow_from_alpha | float | 0 | 0..1 | 0 generates glows from source RGB brightness and colors; 1 generates them from the source alpha channel instead (neutral glow color, no source color picked up, typically brighter); intermediate values interpolate weight and color. Default 0. |
| glow_under_source | float | 0 | 0..1 | 0 combines the glow over the Source-over-Background base; 1 composites the Source over the glow (combined with Background when supplied, or over transparent black); intermediate values blend both layer orders. Default 0. |
| light_background | float | 0 | 0..1 | Blends the Combine result toward an additive light-casting look base + lbg*glow*(0.25 + 0.75*base) (0 = pure Combine, 1 = pure light cast). Default 0. |
| source_opacity | float | 1 | 0..1 | Scales the opacity of the Source input when combined with the glows; does not affect glow generation. Default 1. |
| bg_brightness | float | 1 | 0..8 | Scales the brightness of the optional Background input clip. Default 1; documented range 0 or greater, clean-room cap 8. |
| invert_matte | bool | false | bool | Inverts the optional Matte input (1 - m per channel) so glows are scaled where the matte is black. No effect unless a matte input is supplied. Default off. |
| expand_borders | bool | false | bool | Clean-room border policy for glow taps outside the frame: on = taps are mirrored at the frame borders (glow continues as if borders were expanded); off (default) = taps are clamped, frame borders act like edges so glows stay inside the frame. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity handling: All Opaque treats Source/Background as opaque and forces output alpha 1; Normal unpremultiplies inputs and processes alpha normally; As Premult uses stored premultiplied RGB and keeps the premultiplied result. Default Normal. |
| show_glow_width | bool | true | bool | Documented host on-screen width widget toggle for Glow Width (AE/Premiere only). Kept for parameter parity; it has no visual effect in NinoCut. |

Animatable: brightness, color, threshold, color, glow_width, width_x, width_y, width_red, width_green, width_blue, thickness_red, thickness_green, thickness_blue, affect_alpha, glow_from_alpha, glow_under_source, light_background, source_opacity, bg_brightness. Boolean, enum and integer controls are not animatable (bools/enums are step-valued; integer counts are fixed settings).

## Inputs

- **background** (optional, `--effect-input background=<png>`): Background clip combined with the glows through Bg Brightness. When omitted, the result is computed over transparent black (Source only); the documented "Source is also used as the Background" fallback is approximated by the glow-over-base path.
- **matte** (optional, `--effect-input matte=<png>`): RGB (clamped 0..1) scales the source glow colors before glow generation; a monochrome matte selects glow areas, a color matte tints them. Invert Matte flips it (1 - m).

## Presets

- `documented_defaults`: Documented Sapphire defaults: Brightness 1, Color [1 1 1], Threshold 0, Glow Width 0.4, Width X/Y 1, Width R/G/B 0.5/0.75/1, Subpixel on, Thickness R/G/B 0.5, Combine Screen.
- `thin_triple`: Three thin hollow color rings.
- `soft_orbs`: Soft filled glows with only a hint of ring structure.
- `anamorphic_rings`: Horizontally stretched colored rings.
- `bold_rings`: Bright thick rings from a thresholded source.
- `expand_borders_mirror`: Mirrors taps at frame borders so rings continue smoothly to the frame edge.
- `under_rings`: Rings composited under the Source with light casting (supply --effect-input background=...).
- `threshold_preview`: Shows the thresholded emission map instead of the composite.

## Cost, fuel and limits

- 3 rgba32f passes + final shader (gk_prep, gk_h, gk_v, shader): gk_h and gk_v each perform at most 15 bilinear pass reads (3 channels x 5 taps; a channel with spacing < 0.01 px copies the centre tap); prep reads source + optional matte; final shader reads 3 blur channels + optional background RGBA.
- No noise and no loops beyond the fixed 5-tap kernels; per-pixel work is constant and independent of Glow Width / Width values / Thickness (they only change tap coordinates and weights).
- NinoCut 1.8.0 budget model: 200,000,000 + 1024 fuel per source pixel, clamped at 2,000,000,000. Not render-measured in this authoring pass (no CLI renders were run); parent validates fuel at small sizes.
- Clean-room approximations: ring formation uses a separable 5-tap kernel with a reduced center weight ((1 - Thickness c)/(1.4837319 + 1 - Thickness c)) instead of a true 2D annulus convolution, giving hollow square-ish halos; Expand Borders is approximated by mirrored (on) vs clamped (off) pass sampling within the same output dimensions (no larger canvas). Emission weight, Light Background formula and layered composite are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, host screen widget (Show Glow Width, inert) and preset browser are not implemented.
