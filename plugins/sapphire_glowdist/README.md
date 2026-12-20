# GlowDist

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_glowdist` (catalog `fx-sapphire-glowdist`, vendor Boris FX Sapphire 2027, category Glow Effects, plug-in id `S_GlowDist`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied or consulted; all internal formulas are clean-room definitions documented below and in `SKILL.md`.

## Behaviour





## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 0.8 | 0..8 | Scales the brightness of the glows. Default 0.8; documented range 0 or greater, clean-room cap 8. |
| color | color | #ffffff | color | Scales the color of the glows. Default rgb [1 1 1]. |
| threshold | float | 0.5 | 0..4 | Glows are generated at the edges of areas in the source clip brighter than this value: weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1). 0.9 glows only from the brightest spots; 0 glows for every non-black area. Default 0.5; documented range 0 or greater, clean-room cap 4. |
| color | color | #000000 | color | Raises the threshold on a specific color and thereby reduces glows on source areas containing it: local threshold te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)). Default rgb [0 0 0] (no effect). |
| glow_width | float | 0.1 | 0..4 | Scales the glow distance. Clean-room: per-channel 5-tap Gaussian tap spacing = 0.25 * Glow Width * Width Red/Green/Blue * max(width, height) px. Zero width still enhances bright areas (at 25% receiver attenuation); set Brightness to 0 to pass the Source through unchanged. Default 0.1; documented range 0 or greater, clean-room cap 4. |
| width_red | float | 1 | 0..8 | Scales the red glow distance. With equal Width R/G/B the glow is a single color given by Color; unequal widths make the glow color vary with distance. Default 1; range 0 or greater, cap 8. |
| width_green | float | 1.2 | 0..8 | Scales the green glow distance. Default 1.2; range 0 or greater, cap 8. |
| width_blue | float | 1.4 | 0..8 | Scales the blue glow distance. Default 1.4; range 0 or greater, cap 8. |
| show | enum | Result | Result, Threshold | Result shows the final composite of glow, Source and Background; Threshold shows the unblurred thresholded emission image used to generate the glow (RGB = glow color * weight, opaque). Default Result. |
| combine | enum | Screen | Mult, Add, Screen, Difference, Overlay | How the glow is combined with the Source/Background base (no effect where Light Background = 1): Mult base*glow; Add base+glow; Screen base+glow-base*glow; Difference /base-glow/; Overlay overlay(base, glow). Default Screen. |
| affect_alpha | float | 1 | 0..8 | Scales how much glow opacity enters the output alpha: glow alpha ga = clamp(max(glowR, glowG, glowB) * Affect Alpha, 0, 1), combined over the base alpha. Default 1; documented range 0 or greater, clean-room cap 8. |
| glow_from_alpha | float | 0 | 0..1 | 0 generates glows from source RGB brightness and colors; 1 generates them from the source alpha channel instead (neutral glow color, no source color picked up, typically brighter); intermediate values interpolate weight and color. Default 0. |
| glow_under_source | float | 0 | 0..1 | 0 combines the glow over the Source-over-Background base; 1 composites the Source over the glow (combined with Background when supplied, or over transparent black); intermediate values blend both layer orders. Default 0. |
| light_background | float | 0 | 0..1 | Blends the Combine result toward an additive light-casting look base + lbg*glow*(0.25 + 0.75*base) (0 = pure Combine, 1 = pure light cast). Default 0. |
| source_opacity | float | 1 | 0..1 | Scales the opacity of the Source input when combined with the glows; does not affect glow generation. Default 1. |
| bg_brightness | float | 1 | 0..8 | Scales the brightness of the optional Background input clip. Default 1; documented range 0 or greater, clean-room cap 8. |
| invert_matte | bool | false | bool | Inverts the optional Matte input (1 - m per channel) so glows are scaled where the matte is black. No effect unless a matte input is supplied. Default off. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity handling: All Opaque treats Source/Background as opaque and forces output alpha 1; Normal unpremultiplies inputs and processes alpha normally; As Premult uses stored premultiplied RGB and keeps the premultiplied result. Default Normal. |
| show_glow_width | bool | true | bool | Documented host on-screen width widget toggle for Glow Width (AE/Premiere only). Kept for parameter parity; it has no visual effect in NinoCut. |

Animatable: brightness, color, threshold, color, glow_width, width_red, width_green, width_blue, affect_alpha, glow_from_alpha, glow_under_source, light_background, source_opacity, bg_brightness. Boolean, enum and integer controls are not animatable (bools/enums are step-valued; integer counts are fixed settings).

## Inputs

- **background** (optional, `--effect-input background=<png>`): Background clip combined with the glows through Bg Brightness. When omitted, the result is computed over transparent black (Source only); the documented "Source is also used as the Background" fallback is approximated by the glow-over-base path.
- **matte** (optional, `--effect-input matte=<png>`): RGB (clamped 0..1) scales the source glow colors before glow generation; a monochrome matte selects glow areas, a color matte tints them. Invert Matte flips it (1 - m).

## Presets

- `documented_defaults`: Documented Sapphire defaults: Brightness 0.8, Threshold 0.5, Glow Width 0.1, Width R/G/B 1/1.2/1.4, Combine Screen.
- `cool_halo`: Wider cool-tinted halo around bright edges.
- `warm_edge`: Warm orange edge light with more red spread.
- `neon_add`: Additive neon edge glow from lower threshold.
- `print_tint`: Multiply-combined sepia edge glow for print / duotone looks.
- `alpha_driven`: Glow generated from source alpha with a warm neutral color.
- `under_and_background`: Glow placed under the Source with light casting on the optional background (supply --effect-input background=...).
- `threshold_preview`: Shows the thresholded emission map instead of the composite.

## Cost, fuel and limits

- 3 rgba32f passes + final shader (gd_prep, gd_h, gd_v, shader): prep reads source RGBA + optional matte RGB; gd_h and gd_v each perform at most 15 bilinear pass reads (3 channels x 5 taps; a channel whose tap spacing is < 0.01 px copies the centre tap with 1 read); the final shader reads 3 blur channels + 1 prep alpha + optional background RGBA.
- No noise and no loops beyond the fixed 5-tap kernels; per-pixel work is constant and independent of Glow Width / Width R/G/B (they only move tap coordinates).
- NinoCut 1.8.0 budget model: 200,000,000 + 1024 fuel per source pixel, clamped at 2,000,000,000. Not render-measured in this authoring pass (no CLI renders were run); parent validates fuel at small sizes.
- Clean-room approximations: the emission weight (max-channel brightness above a local threshold), edge-extension factor (1 - 0.75 * local weight), compact 5-tap Gaussian with tap spacing 0.25 * Glow Width * Width c * max(w,h) px, Light Background formula, and layered composite are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, the host screen widget (Show Glow Width, inert) and the preset browser are not implemented.
