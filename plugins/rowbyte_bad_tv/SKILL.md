---
name: mainfx-rowbyte-bad-tv
description: mainfx-rowbyte-bad-tv usage notes for the NinoCut MainFX suite.
---

# Rowbyte Bad TV

Use `com.themikudev.mainfx.rowbyte_bad_tv` for deterministic analog poor-reception TV distortion.

- Time & Mode: `time_control` (Automatic / Manual), `manual_time` (-100..100 s, used in Manual and keyframeable), `distortion_mode` (Stretch clamps edge taps / Tile repeats).
- Distortion: `signal_distortion` (row noise/jitter, default 35%), `scan_distortion` (wavy sine scan, 30%).
- Sync: `horizontal_sync` (hashed tear bands + roll, 20%), `vertical_sync` (roll + jumps, 10%).
- Overlay: `bars_overlay` (moving contrasting ghost bars, 15%), `noise` (animated block grain, 20%).
- Scanlines: `scanline_overlay` (25%), `scanline_speed` (-100..100, 6 px/s per unit, negative reverses), `scanline_thickness` (1..16 px, default 3).
- Mix: `blend_original` (0 = damaged, 100 = source).
- Presets: `classic_bad_reception`, `wavy_vhs`, `sync_loss`, `heavy_static`, `ghost_bars`, `clean_vcr`, `manual_scan_tuning`.
- All damage groups early-out at zero; clean baseline is all distortion/sync/overlay/noise zero (e.g. `clean_vcr`). Output is premultiplied RGBA8, source-sized.
- Fuel: single nearest-tap shader, 4 source fetches per pixel, no passes or loops. No CLI renders were run in this wave.
- Clean-room approximation of Rowbyte Bad TV; defaults/ranges/formulas are explicit NinoCut definitions, not vendor values.
