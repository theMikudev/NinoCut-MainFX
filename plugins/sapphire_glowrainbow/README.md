# GlowRainbow

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_glowrainbow` (catalog `fx-sapphire-glowrainbow`, vendor Boris FX Sapphire 2027, category Glow Effects, plug-in id `S_GlowRainbow`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied or consulted; all internal formulas are clean-room definitions documented below and in `SKILL.md`.

## Behaviour





## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 0.8 | 0..8 | Scales the brightness of the glows. Default 0.8; documented range 0 or greater, clean-room cap 8. The glow is multiplied by the rainbow spectrum color (0..1, mean 0.5); raise Brightness to 1.6+ for stronger rainbow color. |
| color | color | #ffffff | color | Scales the color of the glows (multiplied with the rainbow spectrum). Default rgb [1 1 1]. |
| glow_saturation | float | 1 | -2..8 | Scales the saturation of the rainbow glow colors around their Rec.709 luma: 0 gives monochrome, 1 unchanged, higher values more intense colors, negative inverts chroma. Default 1; documented range any, clean-room cap -2..8. |
| threshold | float | 0.5 | 0..4 | Glows are generated at the edges of areas in the source clip brighter than this value: weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1). 0.9 glows only from the brightest spots; 0 glows for every non-black area. Default 0.5; documented range 0 or greater, clean-room cap 4. |
| color | color | #000000 | color | Raises the threshold on a specific color and thereby reduces glows on source areas containing it: local threshold te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)). Default rgb [0 0 0] (no effect). |
| glow_width | float | 0.42 | 0..4 | Scales the glow distance. Clean-room: 5-tap Gaussian tap spacing = 0.25 * Glow Width * max(width, height) px; the spread also defines the distance proxy d = clamp(1 - 2 * blurredWeight, 0, 1) driving the spectrum. Zero width still enhances bright areas. Default 0.42; documented range 0 or greater, clean-room cap 4. |
| frequency | float | 12 | 0..64 | Frequency of the color pattern in spectrum cycles across the distance proxy d (0 at the threshold edge, 1 far into the darker side). Increase for more cycles through the spectrum. Default 12; documented range 0 or greater, clean-room cap 64. |
| frequency_red | float | 1 | 0..8 | Scales the red frequency: phase_R = Phase + Phase Speed*time + Phase Red + Frequency * Frequency Red * d. Default 1; cap 8. |
| frequency_green | float | 0.9 | 0..8 | Scales the green frequency: phase_G = Phase + Phase Speed*time + Phase Green + Frequency * Frequency Green * d. Default 0.9; cap 8. |
| frequency_blue | float | 0.8 | 0..8 | Scales the blue frequency: phase_B = Phase + Phase Speed*time + Phase Blue + Frequency * Frequency Blue * d. Default 0.8; cap 8. |
| phase | float | 0 | -1000..1000 | Shifts the color pattern (cycles); 1.0 = one full spectrum cycle. Default 0; documented range any, clean-room bounds -1000..1000. |
| phase_speed | float | 1 | -64..64 | If non-zero, the color phase is automatically animated at this speed in cycles per second (phase += Phase Speed * time), causing the color pattern to flow over time. Default 1; documented range any, clean-room bounds -64..64. |
| phase_red | float | 0 | -8..8 | Shifts the red phase (cycles). Default 0; documented range any, clean-room bounds -8..8. |
| phase_green | float | 0 | -8..8 | Shifts the green phase (cycles). Default 0; documented range any, clean-room bounds -8..8. |
| phase_blue | float | 0 | -8..8 | Shifts the blue phase (cycles). Default 0; documented range any, clean-room bounds -8..8. |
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

Animatable: brightness, color, glow_saturation, threshold, color, glow_width, frequency, frequency_red, frequency_green, frequency_blue, phase, phase_speed, phase_red, phase_green, phase_blue, affect_alpha, glow_from_alpha, glow_under_source, light_background, source_opacity, bg_brightness. Boolean, enum and integer controls are not animatable (bools/enums are step-valued; integer counts are fixed settings).

## Inputs

- **background** (optional, `--effect-input background=<png>`): Background clip combined with the glows through Bg Brightness. When omitted, the result is computed over transparent black (Source only); the documented "Source is also used as the Background" fallback is approximated by the glow-over-base path.
- **matte** (optional, `--effect-input matte=<png>`): RGB (clamped 0..1) scales the source glow colors before glow generation; a monochrome matte selects glow areas, a color matte tints them. Invert Matte flips it (1 - m).

## Presets

- `documented_defaults`: Documented Sapphire defaults: Brightness 0.8, Color [1 1 1], Glow Saturation 1, Threshold 0.5, Glow Width 0.42, Frequency 12, Freq R/G/B 1/0.9/0.8, Phase 0, Phase Speed 1, Combine Screen.
- `fast_prism`: Brighter, wider glow with faster color cycling.
- `wide_spectrum`: Fewer, broader spectrum bands from a lower threshold.
- `static_rings`: Frozen color pattern (Phase Speed 0) with dense bands.
- `pastel`: Desaturated soft pastel spectrum.
- `infrared`: Wide channel frequency spacing for an infrared-like palette.
- `add_bloom`: Additive bloom with a shifted phase.
- `alpha_rainbow`: Rainbow glow generated from source alpha.

## Cost, fuel and limits

- 3 rgba32f passes + final shader (gr_prep, gr_h, gr_v, shader): gr_h and gr_v each perform 20 bilinear pass reads (RGBA x 5 taps; centre copy when Glow Width spacing < 0.01 px); prep reads source + optional matte; the final shader reads 3 blurred channels + 1 blurred weight + 1 prep alpha + optional background RGBA and evaluates 3 cos calls.
- No noise and no loops beyond the fixed 5-tap kernels; per-pixel work is constant and independent of Frequency / Glow Width.
- NinoCut 1.8.0 budget model: 200,000,000 + 1024 fuel per source pixel, clamped at 2,000,000,000. Not render-measured in this authoring pass (no CLI renders were run); parent validates fuel at small sizes.
- Clean-room approximations: the spectrum is a procedural cosine palette driven by the distance proxy d = clamp(1 - 2 * blurred threshold weight, 0, 1) (0 at the edge, 1 far into the darker side), not an optical distance transform; with only 5 blur taps high Frequency values can alias along steep falloffs (lower Frequency for smoother bands). Emission weight, edge-extension factor (1 - 0.75 * local weight), Glow Saturation, Light Background formula and layered composite are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, host screen widget (Show Glow Width, inert) and preset browser are not implemented.
