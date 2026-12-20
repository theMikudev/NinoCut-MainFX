---
name: mainfx-bcc-day-for-night
description: mainfx-bcc-day-for-night usage notes for the NinoCut MainFX suite.
---

# BCC+ Day For Night

Use `com.themikudev.mainfx.bcc_day_for_night` to turn daylight exteriors into a convincing moonlit night: underexposure via blue moonlight multiply, optional diffusion and highlight preservation, plus a full color-correction chain.

## Key parameters
- Diffusion: `blur` 0..100% (default 25; 0 = no blur) and `diffusion_opacity` 0..100% (default 30).
- Moonlight: `moonlight_color` (default `#5f7dff`), `moonlight_opacity` 0..100% (default 85), `preserve_highlights` 0..100% (default 40), `exposure_compensation` -3..3 stops (default 0).
- Color Correct: `hue` -180..180, `saturation`/`brightness`/`contrast`/`gamma`/`temperature`/`cyan_magenta`/`red`/`green`/`blue` -100..100, `mix_with_original` 0..100 (100 = source early-out).
- `gpu_rendering` is a parity-only no-op.

## Presets
`classic_moonlight`, `moonlit_noir`, `twilight_lavender`, `teal_thriller`, `soft_dream_night`, `blue_hour`.

## Notes
- 3-tap separable Gaussian diffusion passes + final shader; no extra inputs; RGBA8, same dimensions; premultiplied alpha preserved.
- Raise `exposure_compensation` or lower `moonlight_opacity` if the night look is too dark; raise `preserve_highlights` to keep white objects white.
- Clean-room formulas and approximations are documented in README.md.
