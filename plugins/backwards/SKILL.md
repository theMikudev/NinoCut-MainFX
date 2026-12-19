---
name: mainfx-backwards
description: Usage notes for the Backwards audio effect in the NinoCut MainFX suite.
---

Use `com.themikudev.mainfx.backwards` to play an audio clip in reverse (last frame to first) and optionally swap stereo left/right channels.

- Parameter: `swap_channels` (bool, default `false`). When true and the clip has at least two channels, channels 0 and 1 are exchanged after reversal; mono stays mono and channels 2+ stay in place.
- Presets: `standard` (reverse, preserve channels), `swap_channels` (reverse + L/R swap), `voice_reverse` (reverse dialogue, preserve channels), `stereo_swap_check` (reverse + L/R swap).
- Output formula per frame `n`, channel `c`: `y[n,c] = x[F-1-n, s(c)]`, where `s` swaps 0 and 1 only when `swap_channels` is on and `C >= 2`.
- Apply with `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.backwards --effect-preset swap_channels --session-id <ID> --json` or `--effect-params '{"swap_channels":true}'`.
- Limits: 1-8 channels, 8-192 kHz, up to 16,000,000 interleaved samples; stateless, no buffers, deterministic whole-clip reversal. Duration, sample rate, and channel count are preserved.
