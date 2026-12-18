# Invert

NinoCut MainFX effect com.themikudev.mainfx.invert.

Per-pixel channel inversion. Channel selects a color space and inverts either the whole space or one component: RGB (all additive channels), Red, Green, Blue, HLS/Hue/Lightness/Saturation (RGB-HSL conversion, hue wrapped to 0..1), YIQ/Luminance/In-Phase Chrominance/Quadrature Chrominance (NTSC YIQ conversion, Y inverted as 1-Y, I/Q negated), or Alpha (alpha becomes 1-alpha; straight RGB is kept and re-premultiplied). Blend With Original mixes the effect result over the original (0 = effect, 100 = original).

## After Effects reference
After Effects 27.0.1 -> Channel -> Invert (catalog fx-native-invert). Adobe documents the same 13 Channel options and Blend With Original. Conversion coefficients: standard HSL and NTSC YIQ matrices. GPU/MFR flags from Adobe's page do not apply to NinoCut's RGBA8 WASM effect.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| channel | enum | RGB | RGB, Red, Green, Blue, HLS, Hue, Lightness, Saturation, YIQ, Luminance, In-Phase Chrominance, Quadrature Chrominance, Alpha | Channel/color space to invert. |
| blend_with_original | float | 0.0 | 0..100 (%) | 0 = full effect result, 100 = original. |

## Alpha / behavior
Color modes preserve alpha; alpha mode sets alpha to 1 - alpha and re-premultiplies straight RGB. All color operations run on unpremultiplied RGB. Deterministic per pixel.

## Build
Build.exe --dir plugins\\invert --check --json ; Build.exe --dir plugins\\invert --json
License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
