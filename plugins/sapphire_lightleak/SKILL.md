---
name: mainfx-sapphire_lightleak
description: mainfx-sapphire_lightleak usage notes for the NinoCut MainFX suite.
---

# LightLeak

Use `com.themikudev.mainfx.sapphire_lightleak` (LightLeak) to render procedural colored light-leak patterns over the current layer (background).

- Global: `scale_lights` 0..8 (1), `offset_darks` -8..2 (0), `color` #ffffff, `hue_shift` -4..4 rev (0), `saturation` -2..8 (1), `gamma` 0.1..4 (1), `speed` 0..20 (1), `shift` vec2 [0,0], `flicker_amp` 0..4 (0.2), `flicker_freq` 0..20 (4), `random_motion` 0..4 (0), `random_frequency` 0..20 (4), `seed` 0..1000 (0.123).
- Combine/glow/output: `bg_brightness` 0..4 (1), `combine` = Screen (default) | Add | Leaks Only, `affect_alpha` 0..4 (1), `glow_brightness` 0..4 (1), `glow_width` 0..2 (0.4), `glow_threshold` 0..4 (0.8), `opacity` = All Opaque | Normal (default) | As Premult. Optional `mask` input (Luma/Alpha, `invert_mask`); `blur_mask` is parity-only.
- Elements 1..3 (suffix 1/2/3): `elementN_enable` (on/off/off), `sizeN` (2/2/0.25), `rel_heightN` (2/2/1), `brightnessN` (0.2/1/1), `speedN` (1), `angleN` (175), `centerN` ([0,0]/[-0.5,-0.5]/[0.5,0.5]), `outer_colorN` (#ffff26/#40261a/#333300), `mid_colorN` (#ffb34d/#b31f38/#8c6600), `center_colorN` (#ff1a00/#ffffff/#ffb300), `midpointN` (0.5), `softnessN` (0.4), `noise_ampN` (2/1/0.5), `noise_freqN` (1.5/3/1), `noise_freq_rel_yN` (1), `noise_detailN` (0), `noise_boil_speedN` (1/0/0).
- Presets: default_amber_leak, warm_streak, crimson_double, full_three_add, leaks_only_glow, hue_teal, slow_flicker, mono_gamma.
- Limits: single shader; 1..4 noise3 samples per active element with Noise Amp > 0, 2 noise1 wobble samples per active element with Random Motion > 0, 5-tap background bright-pass glow only when Glow Brightness > 0 and combine != Leaks Only. Clean-room approximations: analytic elliptical gradient elements + noise, glow from background only (not procedural leak).
