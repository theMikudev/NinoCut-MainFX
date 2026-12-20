# GlowNoise

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_glownoise` (catalog `fx-sapphire-glownoise`, vendor Boris FX Sapphire 2027, category Glow Effects, plug-in id `S_GlowNoise`). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied or consulted; all internal formulas are clean-room definitions documented below and in `SKILL.md`.

## Behaviour





## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 2 | 0..8 | Scales the brightness of the glows. Default 2; documented range 0 or greater, clean-room cap 8. The glow is additionally attenuated by the procedural noise texture (Noise Amplitude). |
| color | color | #ffffff | color | Scales the color of the glows; colors and brightness are also affected by the Source and Matte inputs. Default rgb [1 1 1]. |
| threshold | float | 0.5 | 0..4 | Glows are generated from locations in the source clip brighter than this value: weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1). 0.9 glows only from the brightest spots; 0 glows for every non-black area. Default 0.5; documented range 0 or greater, clean-room cap 4. |
| color | color | #000000 | color | Raises the threshold on a specific color and thereby reduces glows on source areas containing it: local threshold te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)). Default rgb [0 0 0] (no effect). |
| glow_width | float | 0.4 | 0..4 | Scales the glow distance. Clean-room: per-channel 5-tap Gaussian tap spacing = 0.25 * Glow Width * Width X/Y * Width Red/Green/Blue * max(width, height) px. Zero width still enhances bright areas (no spread). Default 0.4; documented range 0 or greater, clean-room cap 4. |
| width_x | float | 1 | 0..8 | Scales the horizontal glow width; tap spacing is multiplied by Width X. Set to 0 for vertical-only glow. Default 1; documented range 0 or greater, clean-room cap 8. |
| width_y | float | 1 | 0..8 | Scales the vertical glow width; tap spacing is multiplied by Width Y. Set to 0 for horizontal-only glow. Default 1; documented range 0 or greater, clean-room cap 8. |
| width_red | float | 1 | 0..8 | Scales the red glow distance. Equal Width R/G/B keeps the glow close to the source color; unequal widths vary color with distance. Default 1; cap 8. |
| width_green | float | 1.2 | 0..8 | Scales the green glow distance. Default 1.2; cap 8. |
| width_blue | float | 1.4 | 0..8 | Scales the blue glow distance. Default 1.4; cap 8. |
| subpixel | bool | true | bool | When on (default), tap offsets use continuous sub-pixel positions for smoother animation of the width parameters; when off, tap offsets are rounded to whole pixels. |
| noise_amplitude | float | 1 | 0..8 | Amplitude of the procedural noise attenuating the glows: factor = clamp(1 - 0.5 * Noise Amplitude * (1 - n), 0, 1) where n is the combined noise in 0..1. Set to 0 for a noise-free glow (no noise is evaluated). Default 1; documented range 0 or greater, clean-room cap 8. |
| noise_frequency | float | 40 | 0.1..200 | Spatial frequency of the noise texture in noise cells across the frame width: u = x/width * Noise Frequency. Increase for finer grain, decrease for coarser grain. Default 40; documented range 0.1 or greater, clean-room cap 200. |
| noise_freq_rel_y | float | 1 | 0.02..8 | Relative vertical noise frequency: v = y/height * Noise Frequency * Noise Freq Rel Y. Increase to compress vertically (horizontal streaks), decrease to stretch vertically. Default 1; documented minimum 0.02, clean-room cap 8. |
| noise_octaves | int | 1 | 1..8 | Number of value-noise octaves included; each octave doubles frequency and halves amplitude, the sum is normalized to 0..1. Default 1; documented range 1..10, clean-room cap 8. |
| noise_seed | float | 0.123 | 0..10000 | Seed for the deterministic noise generator (mapped to seed*3.17 + 0.5). Different seeds give different grain; the same seed is repeatable. Default 0.123; documented range 0 or greater, clean-room cap 10000. |
| noise_shift | vec2 | [0, 0] | vec2 (any) | Horizontal/vertical translation of the noise texture (noise cells). Only observable when Jitter Frames = 0. Default [0, 0], range any. |
| spread_speed | vec2 | [0.1, 0] | vec2 (any) | Rate and direction (noise cells per second) at which two noise textures slide over one another when Jitter Frames = 0: texture A is offset by +Spread Speed*time, texture B by -Spread Speed*time and rotated by (+17.3, +9.1) cells; the two are averaged. No effect unless Jitter Frames = 0. Default [0.1, 0], range any. |
| jitter_frames | int | 1 | 0..120 | 0 keeps the noise constant and slides two textures (Spread Speed / Noise Shift); 1 regenerates the noise every frame (fizzling); N > 1 reseeds every N frames (offset floor(frame / N) * 19.19 added to the seed). Default 1; documented range 0 or greater, clean-room cap 120. |
| show | enum | Result | Result, Threshold | Result shows the final composite of glow, Source and Background; Threshold shows the unblurred thresholded emission image used to generate the glow (RGB = glow color * weight, opaque). Default Result. |
| combine | enum | Screen | Mult, Add, Screen, Difference, Overlay | How the glow is combined with the Source/Background base (no effect where Light Background = 1): Mult base*glow; Add base+glow; Screen base+glow-base*glow; Difference /base-glow/; Overlay overlay(base, glow). Default Screen. |
| edge_mode | enum | Reflect | Transparent, Reflect | Behaviour for glow taps outside the source image: Transparent skips out-of-range taps (no glow enters from outside, image borders act as edges); Reflect mirrors taps at the borders. Default Reflect. |
| affect_alpha | float | 1 | 0..8 | Scales how much glow opacity enters the output alpha: glow alpha ga = clamp(max(glowR, glowG, glowB) * Affect Alpha, 0, 1), combined over the base alpha. Default 1; documented range 0 or greater, clean-room cap 8. |
| glow_from_alpha | float | 0 | 0..1 | 0 generates glows from source RGB brightness and colors; 1 generates them from the source alpha channel instead (neutral glow color, no source color picked up, typically brighter); intermediate values interpolate weight and color. Default 0. |
| glow_under_source | float | 0 | 0..1 | 0 combines the glow over the Source-over-Background base; 1 composites the Source over the glow (combined with Background when supplied, or over transparent black); intermediate values blend both layer orders. Default 0. |
| light_background | float | 0 | 0..1 | Blends the Combine result toward an additive light-casting look base + lbg*glow*(0.25 + 0.75*base) (0 = pure Combine, 1 = pure light cast). Default 0. |
| source_opacity | float | 1 | 0..1 | Scales the opacity of the Source input when combined with the glows; does not affect glow generation. Default 1. |
| bg_brightness | float | 1 | 0..8 | Scales the brightness of the optional Background input clip. Default 1; documented range 0 or greater, clean-room cap 8. |
| invert_matte | bool | false | bool | Inverts the optional Matte input (1 - m per channel) so glows are scaled where the matte is black. No effect unless a matte input is supplied. Default off. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity handling: All Opaque treats Source/Background as opaque and forces output alpha 1; Normal unpremultiplies inputs and processes alpha normally; As Premult uses stored premultiplied RGB and keeps the premultiplied result. Default Normal. |
| show_glow_width | bool | true | bool | Documented host on-screen width widget toggle for Glow Width (AE/Premiere only). Kept for parameter parity; it has no visual effect in NinoCut. |

Animatable: brightness, color, threshold, color, glow_width, width_x, width_y, width_red, width_green, width_blue, noise_amplitude, noise_frequency, noise_freq_rel_y, noise_seed, noise_shift, spread_speed, affect_alpha, glow_from_alpha, glow_under_source, light_background, source_opacity, bg_brightness. Boolean, enum and integer controls are not animatable (bools/enums are step-valued; integer counts are fixed settings).

## Inputs

- **background** (optional, `--effect-input background=<png>`): Background clip combined with the glows through Bg Brightness. When omitted, the result is computed over transparent black (Source only); the documented "Source is also used as the Background" fallback is approximated by the glow-over-base path.
- **matte** (optional, `--effect-input matte=<png>`): RGB (clamped 0..1) scales the source glow colors before glow generation; a monochrome matte selects glow areas, a color matte tints them. Invert Matte flips it (1 - m).

## Presets

- `documented_defaults`: Documented Sapphire defaults: Brightness 2, Threshold 0.5, Glow Width 0.4, Width X/Y 1, Width R/G/B 1/1.2/1.4, Noise Amplitude 1, Frequency 40, Octaves 1, Jitter Frames 1, Edge Mode Reflect.
- `fine_fizz`: Finer grain regenerated every frame with stronger brightness.
- `coarse_grain`: Coarse multi-octave grain over a wider glow.
- `static_slide`: Constant jitter-free noise where two textures slide over one another (Spread Speed).
- `anamorphic_static`: Horizontally stretched static noisy glow.
- `neon_pulse`: Colored noisy pulse with jitter every other frame.
- `transparent_edges`: Taps outside the frame are skipped (no reflected grain at borders).
- `under_noise`: Noisy glow composited under the Source with light casting (supply --effect-input background=... for full effect).

## Cost, fuel and limits

- 3 rgba32f passes + final shader (gn_prep, gn_h, gn_v, shader): gn_h and gn_v each perform at most 15 bilinear pass reads (3 channels x 5 taps; centre copy when a channel spacing is < 0.01 px; Transparent Edge Mode skips out-of-range taps); prep reads source + optional matte.
- Procedural noise in the shader: skipped entirely (0 noise calls) when Noise Amplitude <= 0.0001. Otherwise one loop of at most 8 iterations (Noise Octaves clamped 1..8): Jitter Frames > 0 evaluates at most 8 noise2 calls per pixel (seed + floor(frame / Jitter Frames) * 19.19); Jitter Frames = 0 evaluates two textures, at most 16 noise2 calls per pixel. Work is constant and independent of Noise Frequency / Glow Width (they only move coordinates/taps).
- NinoCut 1.8.0 budget model: 200,000,000 + 1024 fuel per source pixel, clamped at 2,000,000,000. Not render-measured in this authoring pass (no CLI renders were run); parent validates fuel at small sizes.
- Clean-room approximations: value-noise octave texture (noise2), grain attenuation factor clamp(1 - 0.5 * Amplitude * (1 - n)), seed mapping and jitter-frames reseed formula, two-sliding-texture average for Jitter Frames = 0, and the noise coordinate scale (cells across frame) are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, host screen widget (Show Glow Width, inert) and preset browser are not implemented.
