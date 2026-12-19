---
name: mainfx-compressor
description: mainfx-compressor usage notes for the NinoCut MainFX suite.
---

Use com.themikudev.mainfx.compressor (catalog fx-native-compressor) as an audio effect (`ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.compressor` or `render start --audio-effect-plugin`). Params: threshold_db -60..0 (default -16), ratio 0.4..30 (default 3), knee_db 0..30 (default 15), attack_ms 0..400 (default 6), release_ms 1..4000 (default 440, ignored while auto_release is true), auto_release bool (default true; bucketed release time clamp(80 + 24*max(over,0), 80, 1200) ms in 140 ms steps), makeup_gain_db -30..30 (default 0), output_limit_db -30..0 (default 0, final peak limiter: instant attack, 50 ms release, hard ceiling C = 10^(limit/20)). Feed-forward log-domain soft-knee compressor with per-channel env/lim state (state_bytes 64, O(1) per sample, ~630 fuel per interleaved sample; 0.5 s stereo 48 kHz uses ~30M of 200M fuel, ~3.3 s max at 48 kHz stereo). Presets: gentle_glue, dialogue, vocal_punch, drum_smash, broadcast_limit, slow_leveling.
