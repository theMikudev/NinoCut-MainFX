---
name: mainfx-videocopilot-twitch
description: mainfx-videocopilot-twitch usage notes for the NinoCut MainFX suite.
---

# VC Twitch

Use `com.themikudev.mainfx.videocopilot_twitch` for rhythmic, synchronised glitch pulses: RGB split, horizontal slice shifts, zoom punches, frame rolls, inversion flashes and static noise.

- Timing: `rate` 0.1..30 Hz (default 6), `hold` 0.05..1 active fraction (default 0.35), `amount` 0..100% operator chance (default 60), `seed` 0..9999 (static).
- Six operators, each with an enable bool (default true) and strength:
  - RGB Split: `op_rgb_split`, `rgb_split` 0..200 px (default 32).
  - Slice Shift: `op_slice_shift`, `slice_shift` 0..100% (default 35), `slices` 2..24 bands (default 7).
  - Zoom Punch: `op_zoom_punch`, `zoom_punch` 0..50% (default 12).
  - Roll: `op_roll`, `roll` 0..100% (default 25).
  - Invert Flash: `op_invert_flash`, `invert_flash` 0..100% (default 50).
  - Static Noise: `op_static_noise`, `static_noise` 0..100% (default 35).
- Synchronisation: one interval clock `k = floor(time * rate)`; a pulse is active while `fract(time * rate) < hold`, and every operator gate/value is hashed from the same `k` and `seed`, so operators fire together.
- Presets: `broadcast_glitch`, `subtle_twitch`, `datamosh_slices`, `vhs_tracking`, `flash_frame`, `rgb_stutter`.
- Animate `rate`, `hold`, `amount` and operator strengths/toggles; `seed` is static. Output is fully deterministic per frame with no persistent state. No extra inputs.
- Clean-room note: the vendor publishes only "6 built-in operators / 25 presets" synchronised randomly - operator names, controls and formulas are undocumented, so these six operators and presets are approximations (see README.md).
- Performance/fuel: single pass, zero extra taps outside active pulses, at most 3 bilinear taps per active pixel; well inside the `min(2e9, 2e8 + width*height*1024)` fuel budget at 1080p.
