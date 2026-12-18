# Noise

NinoCut MainFX effect `com.themikudev.mainfx.noise` (After Effects 27.0.1 Noise & Grain, catalog `fx-native-noise`).

For each pixel, `hash3` produces deterministic uniform values in [0,1) seeded by pixel coordinates and the current frame (so noise changes per frame deterministically). Each channel adds `(hash * 2 - 1) * amount` in straight RGB units.
- **Use Color Noise on**: independent noise for red, green and blue.
- **Use Color Noise off**: one monochrome noise value added to all three channels.
- **Clipping on**: clamps RGB to 0..1 before premultiplication.
- **Clipping off**: leaves values unclamped in the float shader; the RGBA8 host output still quantizes to 0..1.

Alpha is preserved. There is no random seed parameter in After Effects; NinoCut's noise is deterministic per frame and coordinate.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount_of_noise | float | 10 | 0..100 (percent) | Magnitude of random per-pixel noise added to RGB. |
| use_color_noise | bool | false | bool | On: independent noise per R/G/B channel. Off: monochrome noise. |
| clipping | bool | true | bool | Clamp noisy RGB to 0..1 before premultiplication. |

## Notes
Adobe does not document numeric defaults/ranges; NinoCut uses 0..100% amount (default 10%) and deterministic hash noise. Frames differ deterministically; rendering the same frame twice yields identical noise.