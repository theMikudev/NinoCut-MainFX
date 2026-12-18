# CC Radial Fast Blur

NinoCut MainFX effect `com.themikudev.mainfx.cc_radial_fast_blur` (After Effects 27.0.1 CC Radial Fast Blur, catalog `fx-native-cc-radial-fast-blur`).

Around **Center** (normalized vec2, default [0.5,0.5]), samples the premultiplied source at scaled positions `q = center + (p - center) * s`, with `s` evenly spanning from `max(0.02, 1 - amount/200)` to `1 + amount/200` (Amount 0..100%). Sample count is `clamp(round(amount/4)+2, 2, 25)`; all samples use bilinear filtering with clamped addressing.
- **Standard**: average of all radial samples (RGBA).
- **Brightest**: keeps the sample with the highest premultiplied Rec.709 luminance.
- **Darkest**: keeps the sample with the lowest premultiplied Rec.709 luminance.

Amount 0 copies the source. Larger amounts produce stronger zoom/streak blur radiating from the center; output is clamped RGBA8.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Zoom blur center in normalized layer coordinates. |
| amount | float | 20 | 0..100 (percent zoom span) | Amount |
| zoom | enum | "Standard" | Standard, Brightest, Darkest | Standard averages samples; Brightest/Darkest pick the brightest/darkest sample along the radial line. |

## Notes
Adobe's manual documents Center, Amount and Zoom (Standard, Brightest, Darkest) without numeric defaults or the exact zoom-scale mapping. NinoCut uses Amount 20 default and the symmetric scale-span model above; capped at 25 samples for bounded rendering.