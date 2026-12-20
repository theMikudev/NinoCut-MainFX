# BCC Chroma Bands

NinoCut MainFX effect `com.themikudev.mainfx.bcc_chroma_bands` - a clean-room remake of the documented Boris FX Continuum 2027 **BCC+ Chroma Bands** (category BCC Lights), implemented only from public research notes (`research/parts/third_continuum.md`) and the published control list. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Generates customizable rainbow diffraction patterns around a light source, imitating how a prism disperses light. Radial rainbow strips (**Cycles**) with soft edges (**Softness**) are broken into a fan of angular rays (**Density**, **Taper**), shaped by radial reach/twist (**Spread**) and an inner hold-out (**Offset**), scaled and stretched (**Scale**, **Aspect**), rotated (**Angle**), colored by saturation (**Chroma**) and **Color** tint, textured with deterministic **Noise**, and composited over the source by **Blend**, **Brightness** and **Mix with Original** or isolated with **View = Element**.

### Documented controls (research basis)

The research notes list 18 controls/notes in 1 group: **View** (Output, Element), **Blend**, **Brightness**, **Color**, **Scale**, **Aspect**, **Softness**, **Chroma**, **Angle**, **Cycles**, **Density**, **Taper**, **Spread**, **Offset**, **Noise**, **GPU Rendering** (Default, 16 Bit Float, 32 Bit Float, Disabled), plus the shared Mix with Original note. The notes explicitly say that defaults, ranges, blend-mode lists and internal operation are undocumented. Clean-room additions are `center` (the docs give no position control), `mix_with_original`, and explicit blend options; `gpu_rendering` is parity-only.

### Clean-room formulas and defaults

1. **Polar frame.** With light centre `C = center*(W,H)`, pixel offset `d = (x,y) - C` is rotated by `angle` and horizontally divided by `Aspect` (clamped 0.25..4). `r = |d| / (min(W,H)*0.5*Scale/100)`; inner coordinate `u = r - Offset/100`.
2. **Radial rainbow bands.** If `u <= 0` the pixel is dark. `phase = u * Cycles`; fractional `p = fract(phase)`; `edge = mix(0.012, 0.48, Softness/100)`; `band = smoothstep(0, edge, p) * smoothstep(0, edge, 1-p)`. Hue `h = p` traverses the full HSV spectrum once per cycle (red -> yellow -> green -> cyan -> blue -> magenta), so each cycle is a complete rainbow strip with softened ends.
3. **Angular rays.** `theta = atan2(ry, rx)`; twist `= Spread * 1.35 * sin(phase*pi)`; raw ray `R = 0.5 + 0.5*cos(theta*Density + twist)`; exponent `e = max(mix(0.55, 7.0, Taper/100) * (1 - 0.65*Softness/100), 0.15)`; `ray = R^e`. Higher Taper narrows rays into sharp dispersion spikes; higher Softness broadens them.
4. **Radial envelope.** `inner = smoothstep(0, 0.06 + 0.24*Softness/100, u)`; `falloff = exp(-u * mix(2.5, 0.5, Spread/100))`. Lower Spread gives tight short clusters, higher Spread reaches far across the frame.
5. **Noise.** If Noise > 0, intensity is multiplied by `1 - Noise/100 * 0.7 * (1 - noise2(x*0.014+3.7, y*0.014+1.3, 41))`; the lookup is skipped at Noise 0.
6. **Spectrum and tint.** Saturation `Chroma/100` interpolates each HSV channel from white (0) to full rainbow (100) using `chan(h,o)=clamp(|fract(h+o)*6-3|-1,0,1)` with R/G/B offsets 1, 2/3, 1/3. Multiply by `Color.rgb * Color.a` and Energy `= band * ray * inner * falloff * Brightness/100`.
7. **Element view.** Outputs the clamped element channels as premultiplied RGB with alpha = strongest channel.
8. **Output view.** Source straight RGB is combined with the clamped element channels E per **Blend**: Add `base+E`, Screen `1-(1-base)(1-E)`, Lighten `max(base,E)`, Overlay, Soft Light, Normal `mix(base, E, alphaE)`. Result is mixed toward the original straight source by Mix with Original/100. Output alpha = `srcA + alphaE*(1-srcA)*(1-mix)`; RGB is premultiplied by that alpha.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Element | Effect controls |
| center | vec2 | [0.5, 0.5] | normalized | Effect controls |
| blend_mode | enum | Screen | Add, Screen, Lighten, Overlay, Soft Light, Normal | Effect controls |
| brightness | float | 140 | 0..500 (%) | Effect controls |
| color | color | #ffffff | color | Effect controls |
| scale | float | 100 | 10..500 (%) | Effect controls |
| aspect | float | 1.0 | 0.25..4.0 | Effect controls |
| softness | float | 40 | 0..100 (%) | Effect controls |
| chroma | float | 100 | 0..100 (%) | Effect controls |
| angle | float | 0 | -180..180 (degrees) | Effect controls |
| cycles | int | 4 | 1..16 | Effect controls |
| density | int | 12 | 1..48 | Effect controls |
| taper | float | 55 | 0..100 (%) | Effect controls |
| spread | float | 55 | 0..100 (%) | Effect controls |
| offset | float | 10 | 0..150 (%) | Effect controls |
| noise | float | 12 | 0..100 (%) | Effect controls |
| mix_with_original | float | 0 | 0..100 (%) | Effect controls |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls |

No extra inputs.

## Presets

`prism_bloom`, `solar_flare`, `tight_grating`, `pastel_optic`, `element_only`, `magenta_neon`, `soft_optic`.

## Alpha

Input/output are premultiplied RGBA8 at source dimensions. Element view outputs premultiplied element RGB with alpha = max channel. Output view preserves source alpha and expands it with element coverage when compositing onto transparent pixels, scaled down as Mix with Original approaches 100.

## Fuel and limits

Single shader pass, zero image taps. One `noise2` lookup per pixel only when Noise > 0; all other work is closed-form arithmetic/trigonometric with an early skip when the pixel lies inside Offset or Brightness is 0. No loops, passes, buffers, state or extra inputs. Designed for the SDK 1.8.0 fuel budget `min(2,000,000,000, 200,000,000 + pixels*1024)`. Build-only validation was used; no CLI renders were run.

## Approximations

- Exact BCC Chroma Bands math, defaults, ranges, blend list and preset looks are unpublished; the polar rainbow formulation, hue traversal, ray exponent, falloff law and blend formulas are clean-room choices.
- `center` is added by this remake because the consulted control list has no position control; `gpu_rendering` is parity-only.
- The pattern is straight RGBA8 0..1 math without HDR overbright values.

## Build

`Build.exe --dir plugins\bcc_chroma_bands --check --json` then `Build.exe --dir plugins\bcc_chroma_bands --out D:\fx\ninocut-fx-test\wave9\bcc_chroma_bands\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
