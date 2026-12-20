---
name: mainfx-sapphire-flicker
description: mainfx-sapphire-flicker usage notes for the NinoCut MainFX suite.
---

# Flicker

Use `com.themikudev.mainfx.sapphire_flicker` (Sapphire 2027 Flicker, clean-room remake) to add random, periodic-wave or mixed brightness/color flicker to a clip over time. No optional inputs; animate it over a frame range.

- Master: `amplitude` (0..4, default 0.2) scales all flicker; 0 is a pass-through (times `brightness`, default 1). Animate `amplitude` or `seed` is static.
- Random: `rand_luma_amp` (0..8, default 1) smooth random brightness flicker, `rand_color_amp` (0..8, default 0) independent RGB random flicker, `rand_freq` (0..120 Hz, default 30; noise advances rand_freq/(fps*4) cells per frame), `seed` (default 0.123).
- Wave: `wave_amp` (0..8, default 0), `wave_freq` (0..120 Hz cycles/sec, default 5), `wave_r_phase` / `wave_g_phase` / `wave_b_phase` (revolutions, default 0; offsets such as 0, 0.333, 0.667 give cycling RGB bands).
- Channels: `red_amp`, `green_amp`, `blue_amp` (0..8, default 1) scale flicker per channel. Gain = 1 + amplitude * amp_c * (rand_luma_amp*nl + rand_color_amp*n_c + wave_amp*w_c); negative gains clamp to 0.
- Output: premultiplied source RGB * gain * brightness, clamped to [0, alpha]; alpha is preserved. Same dimensions, RGBA8.
- Presets: `documented_defaults`, `silent_film`, `heavy_strobe`, `projector_warm`, `color_flicker`, `rainbow_wave`, `slow_pulse`, `red_channel_only`.
- Clean-room approximations: random flicker is smooth value noise (noise1) sampled at rand_freq/(fps*4) cells per frame and waves are plain sines; Sapphire's internal noise/wave formulas are undocumented. Cost: <= 4 noise1 + 3 sin per pixel, single pass.
