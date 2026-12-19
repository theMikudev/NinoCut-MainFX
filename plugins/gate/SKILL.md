---
name: mainfx-gate
description: mainfx-gate usage notes for the NinoCut MainFX suite (After Effects Gate audio effect).
---

Use `com.themikudev.mainfx.gate` (audio media) to mute audio below a threshold and shape opening, hold and closing. Params: `threshold` -60..0 dB (default -60), `attack` 0..1000 ms (default 10), `hold` 0..2500 ms (default 40), `release` 5..4000 ms (default 220); all animatable floats, evaluated at frame 0 for audio processing. `threshold` is compared against the instantaneous per-channel absolute sample level `10^(threshold/20)`; the gain ramps linearly 0..1 over `attack` ms and 1..0 over `release` ms after `hold` ms below threshold. Per-channel state is 64 bytes; supports 1-8 channels, 8000-192000 Hz, up to 16M interleaved samples.

Presets: `noise_cleanup` (clean hiss), `dramatic_cut` (hard cuts), `gentle_fade` (soft fades), `tight_gate` (percussion), `slow_swell` (slow ambience). Tip: start at -60 dB and raise `threshold` until background noise disappears without cutting the natural decay of the main audio. Attack 0 opens immediately; Release 5 closes abruptly. Run with `ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.gate [--effect-preset noise_cleanup] --session-id <ID> --json`.
