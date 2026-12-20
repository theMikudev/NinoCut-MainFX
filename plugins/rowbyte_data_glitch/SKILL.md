---
name: mainfx-rowbyte-data-glitch
description: mainfx-rowbyte-data-glitch usage notes for the NinoCut MainFX suite.
---

# Rowbyte Data Glitch

Use `com.themikudev.mainfx.rowbyte_data_glitch` for deterministic digital data-corruption glitches with four generators (Scan, Block, Offset, Rect).

- Global: `glitch_count` (int 1..32, default 4), `animation_rate` (0..60 steps/s, default 12; 0 = frozen), `scan_type` (Image / Strip), `strip_size` (4..1024 px, default 64), `seed` (0..9999), `color_space` (RGB / YUV), `compression_quality` (0..100, default 75; lower = coarser quantization).
- Per-generator controls:
  - Scan: `scan_glitch_amount`, `scan_glitch_amplitude`, `scan_apply_to`, `scan_per_channel_seed`.
  - Block: `block_glitch_amount`, `block_glitch_amplitude`, `block_apply_to`, `block_per_channel_seed`.
  - Offset: `offset_glitch_amount`, `offset_glitch_amplitude`, `offset_apply_to`, `offset_per_channel_seed`.
  - Rect: `rect_glitch_amount`, `rect_glitch_amplitude`, `rect_apply_to`, `rect_per_channel_seed`.
  - `*_apply_to` options: All, Red / Y, Green / U, Blue / V (third channel name depends on Color Space).
- Inputs (optional): `quality_map` (luma multiplies Compression Quality; black = zero quality) and `block_map` (luma gates where block glitches appear) via `--effect-input quality_map=...`. Maps are normalized-sampled nearest.
- Alpha: `alpha_mode` Normal (premultiplied, alpha follows source) / Opaque (unpremultiplied taps, opaque output) / Force (premultiplied taps, forced opaque output).
- Presets: `satellite_transmission`, `block_storm`, `scan_cascade`, `rgb_data_mosh`, `yuv_chroma_corruption`, `frozen_artifact`, `graphics_strip_glitch`, `clean_feed`.
- Use Strip mode for type/logos and Image mode for footage; disable a generator with amount 0. All generators zero + quality 100 = clean feed.
- Fuel: single shader, 3-channel loop, 9-12 nearest source taps (Opaque adds alpha taps), optional maps add 3 taps each; generators early-out at amount 0. No CLI renders were run in this wave.
- Clean-room approximation of Rowbyte Data Glitch; defaults/ranges/formulas/alpha semantics are explicit NinoCut definitions.
