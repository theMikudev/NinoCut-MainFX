---
name: mainfx-flange-chorus
description: mainfx-flange-chorus usage notes for the NinoCut MainFX suite (audio Flange & Chorus effect).
---

# Flange & Chorus (audio)

Use `com.themikudev.mainfx.flange_chorus` (catalog `fx-native-flange-chorus`) as an audio effect (`effect.media = "audio"`) via `ninocut audio effect ... --plugin com.themikudev.mainfx.flange_chorus` or `render start --audio-effect-plugin com.themikudev.mainfx.flange_chorus`.

## When to use
- Flange: keep `voice_separation_time` at 6 ms or lower with moderate `modulation_depth`; try `--effect-preset flange` or `jet_flange` (inverted wet phase).
- Chorus / thickening: use 20-40 ms separation with 3-6 voices; `--effect-preset chorus` is the documented recipe (40 ms, 4 voices, 0.1 Hz, 50%, 90 degrees, Stereo Voices on, Dry 50%, Wet 50%).

## Controls and ranges
- `voice_separation_time` 0..50 ms (default 4); `voices` 1..8 (default 2); `modulation_rate` 0..10 Hz (default 0.5); `modulation_depth` 0..100 % (default 50, relative to separation); `voice_phase_change` 0..360 deg (default 180; 360/Voices is a good value).
- `invert_phase` (default false) negates the wet signal; `stereo_voices` (default false) sends voice 1 to left, voice 2 to right, etc.
- `dry_out` and `wet_out` 0..100 % (defaults 50/50). Keep both at 50% or lower for headroom.

## Presets
flange, chorus, jet_flange, deep_flange, wide_chorus, subtle_chorus.

## Limits and behavior
- Feed-forward multi-voice delay read from the original input with linear interpolation; no feedback, no state (`state_bytes` 0), parameters compiled at frame 0 (static per run).
- Wet signal is the per-channel mean of active voices; mono streams receive all voices on channel 0; with Stereo Voices and an odd voice count the last voice has no partner on its channel. Channels 2..7 pass through dry only.
- Delay is never clipped by a buffer: `input_at` reads pre-input frames as 0, so delayed voices fade in over the first `(voices+1) * separation` seconds.
