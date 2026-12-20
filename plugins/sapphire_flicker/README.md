# Flicker

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_flicker` (vendor Boris FX Sapphire 2027, category Flicker Tools, plug-in identifier `S_Flicker`). Clean-room remake implemented only from public documentation and paraphrased research notes (`research/parts/third_sapphire.md`, Boris FX Sapphire AE documentation for Flicker). No Boris FX source code, binaries, presets or assets were copied or used.

## Behavior

Scales the source clip's colors by differing amounts over time to create flicker. The pattern can be random, a periodic wave, or a mix of both. Documented controls: Amplitude, Rand Luma Amp, Rand Color Amp, Rand Freq, Wave Amp, Wave Freq, Wave R/G/B Phase, Red/Green/Blue Amp, Brightness and Seed. There are no optional inputs; the effect uses only the Source clip.

## Clean-room math and approximations

The official documentation describes the controls and defaults but not the noise/wave formulas. The following math is exact for this plugin and chosen clean-room:

1. **Random flicker** (smooth value noise in time): noise coordinate `rx = frame * rand_freq / (max(fps, 1) * 4) + seed * 13.7`. Luma noise `nl = 2 * noise1(rx, seed + 1) - 1`; color noises `nr/ng/nb = 2 * noise1(rx + 31.7/57.3/83.1, seed + 2/3/4) - 1`, each in [-1, 1]. The `/ 4` scale means that at `rand_freq = fps` one noise cell spans four frames, matching the documented "smooth but random" behavior; at very high frequencies the noise becomes frame-to-frame random.
2. **Wave flicker**: `wr = sin(2*pi*(frame * wave_freq / max(fps, 1) + wave_r_phase))` (same for G/B), i.e. Wave Freq is in cycles per second and phases are in revolutions.
3. **Per-channel gain**: `gain_c = 1 + amplitude * amp_c * (rand_luma_amp * nl + rand_color_amp * n_c + wave_amp * w_c)` for c in R, G, B with `amp_c` = Red/Green/Blue Amp. Gains are clamped below at 0 so extreme settings cannot invert colors.
4. **Output**: `rgb = clamp(premultiplied_source_rgb * gain_c * brightness, 0, alpha)`; alpha is unchanged. The RGBA8 source is already premultiplied, so scaling premultiplied RGB preserves a valid premultiplied result. With Amplitude 0 the shader takes an early-out that passes the source through scaled only by Brightness.

## Parameters

See `marketplace.json` for types, defaults, bounds, labels, groups and descriptions. Groups: Flicker (`amplitude`), Random (`rand_luma_amp`, `rand_color_amp`, `rand_freq`, `seed`), Wave (`wave_amp`, `wave_freq`, `wave_r_phase`, `wave_g_phase`, `wave_b_phase`), Channels (`red_amp`, `green_amp`, `blue_amp`), Output (`brightness`). Documented defaults: amplitude 0.2, rand_luma_amp 1, rand_color_amp 0, rand_freq 30, wave_amp 0, wave_freq 5, phases 0, channel amps 1, brightness 1, seed 0.123.

## Output

Single `rgba8`, dimensions `same`, premultiplied RGBA. No optional inputs.

## Presets

`documented_defaults`, `silent_film`, `heavy_strobe`, `projector_warm`, `color_flicker`, `rainbow_wave`, `slow_pulse`, `red_channel_only`.

## Performance and fuel

One pass, no named buffers, no state. At most four `noise1` evaluations and three `sin` evaluations per pixel plus a few multiplies; Amplitude 0 short-circuits after reading the source. Cost is independent of resolution and parameter magnitude other than these fixed counts. Built with SDK 1.8.0; not render-verified in this authoring pass.
