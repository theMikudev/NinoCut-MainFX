# GrainStatic

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_grainstatic` (catalog `fx-sapphire-grainstatic`, vendor Boris FX Sapphire 2027, category Film Effects & Grain, plug-in id S_GrainStatic). Built only from the public Boris FX documentation summary and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions.

## Behaviour

GrainStatic applies random monochrome and/or colour noise at specified amplitudes to every pixel. Unlike other grain effects it has **no pixel-to-pixel coherence**, so its appearance changes with output resolution.

- **Colour static** (per pixel, per RGB channel c): `delta_c = (hash3(x + 0.5 + ox_c, y + 0.5 + oy_c, key_c) * 2 - 1) * ColorAmplitude * ColorScale_c`, where `ColorScale_c` is clamped to -4..4. Channel offsets: R (3.7, 1.3, +0.7), G (11.3, 7.9, +5.1), B (29.1, 19.7, +9.3).
- **Black-and-white static**: one signed scalar `delta_bw = (hash3(x + 44.4, y + 31.6, key + 13.7) * 2 - 1) * BwAmplitude` added equally to R, G and B. It is not tinted by Color Scale.
- **Frame animation (clean-room)**: the noise key includes `(floor(frame) + 1) * 17.31`, so the static is re-randomised every frame. GrainStatic documents no Seed or Jitter Frames controls; identical frames always reproduce identically.
- **Application**: grain is added to straight source RGB (source unpremultiplied by alpha, clamped 0..1), clamped, then re-premultiplied by the source alpha. Source alpha is preserved. Fully transparent pixels stay 0.
- **Mask** (optional `mask` input, active only when NinoCut `use_mask` is on and the input is supplied): **Mask Use** Luma = Rec.709 luminance of straight mask RGB, Alpha = mask alpha; **Blur Mask** applies a fixed normalized 5-tap separable Gaussian at offsets `k*sigma` px; **Invert Mask** flips the matte; result = `mix(Source, GrainResult, matte)` (white = grain result).
- **Neutral early-out**: when Color Amplitude and Bw Amplitude are both <= 0.00001 the shader is an exact identity (no mask work affects the output).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| color_scale | color | [1,1,1] | -4..4 per channel | Scales the colour of the static per channel (positive and negative values). |
| color_amplitude | float | 0.1 | 0..4 | Amplitude of colour static; documented 0 or greater, capped at 4. |
| bw_amplitude | float | 0 | 0..4 | Amplitude of black-and-white static added equally to RGB; documented 0 or greater, capped at 4. |
| use_mask | bool | false | bool | NinoCut integration toggle for the optional mask input. |
| mask_use | enum | "Luma" | Luma, Alpha | Mask channel selection. |
| blur_mask | float | 0.05 | 0..100 px | Gaussian sigma of the fixed 5-tap separable mask blur. |
| invert_mask | bool | false | bool | Invert the matte. |

## Inputs

- **mask** (optional, role matte, `--effect-input mask=<png>`): result/source blend matte, active only when `use_mask` is on.

## Presets

- `documented_defaults`: Color Amplitude 0.1, Bw Amplitude 0, white scale.
- `mono_static`: BW-only static (Bw Amplitude 0.25).
- `heavy_color_static`: 0.35 colour static, Color Scale [1.3, 0.75, 1.6].
- `analog_snow`: mixed 0.15 colour + 0.15 BW snow.
- `masked_static`: 0.2 colour + 0.1 BW through a Blur Mask 2 matte (needs mask input).
- `inverted_matte_static`: 0.18 colour + 0.08 BW applied where an Alpha matte is black (needs mask input).

## Cost, fuel and limits

- 3 rgba32f mask passes + final shader (4 pass units). Mask passes exit without sampling when no mask is active; with an active mask they cost at most 1 + 5 + 5 scalar taps per pixel.
- Final shader: 4 `hash3` calls per pixel (R, G, B, BW) plus arithmetic and, only with an active mask, one scalar pass read. No loops, no noise2/noise3 builtins, no source resampling. This is a constant per-pixel cost independent of amplitude and frame size.
- Clean-room approximations: the hash3 white-noise basis, fixed per-channel offsets, per-frame re-randomisation (no Seed/Jitter controls exist in the documented GrainStatic table), and the fixed 5-tap matte blur are definitions, not Boris FX internals. Mocha/tracking, preset browser and host widgets are not implemented. Output is premultiplied RGBA8 at source dimensions.
