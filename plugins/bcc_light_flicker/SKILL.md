---
name: mainfx-bcc-light-flicker
description: mainfx-bcc-light-flicker usage notes for the NinoCut MainFX suite.
---

# BCC+ Light Flicker

Use `com.themikudev.mainfx.bcc_light_flicker` to add deterministic procedural light flicker (brightening flashes, dark dropouts or both), optional radial RGB prism fringing and post color correction.

## Key parameters (group "Effect controls")
- `speed` 0..20 cycles/s (default 4), `amount` 0..100% (default 30; 0 = early-out).
- `red_amount` / `green_amount` / `blue_amount` 0..100% (default 100): per-channel flicker depth.
- `flicker_type` (group "Flicker Type"): `Smooth`, `Spiky`, `Linear`.
- `flicker_style` (group "Flicker Style"): `Brighten Only`, `Darken Only`, `Alternate Bright and Dark`, `Bidirectional` (default).
- `time_symmetry` 0..100% (default 50), `flatness` 0..100% (default 20), `flicker_randomness` 0..100% (30), `intensity_randomness` 0..100% (30), `noise` 0..100% (5), `noise_smoothing` 0..100% (50), `random_seed` 0..10000.
- Prism Group: `prism_enable` (false), `prism_amount` 0..100%, `prism_weight` 0..100%, `prism_short_color` / `prism_mid_color` / `prism_long_color`.
- Color Correct Group: `enable` (true) with `hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue`, `mix_with_original` 0..100%, `gpu_rendering` (parity no-op).

## Presets
`warm_tungsten_flicker`, `fluorescent_buzz`, `old_projector`, `candle_dropouts`, `neon_pulse`, `subtle_mains`.

## Notes
- Single pass, deterministic from `time`/`frame` and `random_seed`; source-sized RGBA8 output; alpha preserved.
- Curve View / Time View preview overlays are omitted; formulas are clean-room approximations documented in README.md.
