---
name: mainfx-reverb
description: mainfx-reverb usage notes for the NinoCut MainFX audio suite (After Effects Audio Reverb remake).
---

# Reverb (com.themikudev.mainfx.reverb)

Use `com.themikudev.mainfx.reverb` as an audio effect (`--plugin com.themikudev.mainfx.reverb` with `ninocut audio effect`, or `--audio-effect-plugin` on `render start`) to add a spacious or acoustically live interior to audio. Media is audio (ABI ninocut.audio-effect/v1); stereo channels 0/1 get independent reverb networks, channels 2..7 receive the averaged stereo wet signal.

## Parameters (float, percent unless noted; all animatable)
- `reverb_time` (ms, 0..300, default 60): wet pre-delay between the original audio and the reverb network; capped at 16384 samples (341 ms at 48 kHz, 170 ms at 96 kHz).
- `diffusion` (0..100, default 50): scatter; allpass coefficient 0.72 * diffusion/100.
- `decay` (0..100, default 50): tail length; RT60 = 0.12 + 5.88 * (decay/100)^1.5 s (0.12..6.0 s).
- `brightness` (0..100, default 50): tail high-frequency detail; 100 = undamped feedback, 0 = heavy feedback lowpass (damp 0.92).
- `dry_out` (0..100, default 50): original signal level.
- `wet_out` (0..100, default 50): reverberated signal level.

## Recommended settings
- Subtle room: `--effect-preset small_room` (reverb_time 25, decay 28, dry 70 / wet 30).
- Hall: `--effect-preset large_hall`; big space: `--effect-preset cathedral` (reverb_time 280, decay 100).
- Bright plate: `--effect-preset lush_plate`; dark room: `--effect-preset dark_chamber`; fully wet: `--effect-preset wet_only`.
- Keep dry_out + wet_out near 100 for level-matched mixes; large decay with wet_out > 80 can exceed 0 dBFS and is clamped to PCM16 on output.

## Limits to respect when choosing it
- Fuel budget is 200M per audio call; at 48 kHz this plugin costs ~78.5M for 0.5 s stereo (~3300 fuel per stereo frame), so keep clips short (roughly up to 1.2 s stereo or 2.5 s mono at 48 kHz).
- State is 260480 bytes of persistent delay lines; stereo only (multichannel channels 2..7 share the averaged stereo wet).
- Sample rates 8..192 kHz; delay times shorten below 12 kHz and above 96 kHz.

## Example
```powershell
ninocut audio effect input.wav output.wav --plugin com.themikudev.mainfx.reverb --effect-preset large_hall --session-id <ID> --json
ninocut audio effect input.wav plate.wav --plugin com.themikudev.mainfx.reverb --effect-preset lush_plate --effect-params '{"wet_out":45,"brightness":80}' --session-id <ID> --json
```
