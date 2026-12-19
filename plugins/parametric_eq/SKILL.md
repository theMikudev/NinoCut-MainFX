---
name: mainfx-parametric-eq
description: mainfx-parametric-eq usage notes for the NinoCut MainFX suite.
---

Use com.themikudev.mainfx.parametric_eq (catalog fx-native-parametric-eq) as an audio effect: `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.parametric_eq --effect-preset bass_boost` or `render start --audio-effect-plugin com.themikudev.mainfx.parametric_eq`.

Controls (three independent peaking bands, 1..3; audio only, no image output):
- band1_enabled / band2_enabled / band3_enabled: bool, default true (AE response-graph colors: band 1 red, band 2 green, band 3 blue).
- band1_frequency (default 100 Hz), band2_frequency (1000 Hz), band3_frequency (8000 Hz): float 20..20000 Hz, clamped internally to 0.49 x sample rate.
- band1_bandwidth / band2_bandwidth / band3_bandwidth: float 0.1..5.0 octaves, default 1.0; Q = sqrt(2^BW) / (2^BW - 1).
- band1_boost_cut / band2_boost_cut / band3_boost_cut: float -18..+18 dB, default 0; positive boosts, negative cuts, 0 dB bypasses the band (flat is an f32 passthrough at unity gain).

DSP: RBJ peaking biquads, A = 10^(dB/40), w0 = 2*pi*fc/sr, alpha = sin(w0)/(2Q), normalized b0,b1,b2,a2 (a1 = b1), transposed Direct Form II per channel, bands cascaded 1 -> 2 -> 3. Coefficients are designed once on the first sample of each process_audio call (params are constant per call) and stored in persistent state (240 bytes: eq_filter[48] delay slots + eq_coef[12] coefficients).

Presets: flat, bass_boost (100 Hz +6 dB, 1.5 oct), beep_cut (1 kHz -15 dB, 0.25 oct), presence_boost (3 kHz +4.5 dB), air_boost (10 kHz +6 dB, 1.5 oct), smile_curve (80 Hz +4 dB, 800 Hz -3 dB, 8 kHz +4 dB).

Limits: 1..8 channels, 8000..192000 Hz, max 16,000,000 interleaved samples per call, 200M fuel per call (measured on 0.5 s stereo 48 kHz: 7.47M fuel flat, 19.95M one active band, 44.91M three active bands; about 2.2 s stereo 48 kHz with three active bands, about 5 s with one; chunk longer material across calls). No limiter after boost (PCM16 conversion clamps to [-1, 1]). No response graph, no shelf filters, no mid/side.
