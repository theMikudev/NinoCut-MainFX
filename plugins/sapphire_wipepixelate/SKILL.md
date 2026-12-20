---
name: mainfx-sapphire_wipepixelate
description: mainfx-sapphire_wipepixelate usage notes for the NinoCut MainFX suite.
---

# WipePixelate

Use `com.themikudev.mainfx.sapphire_wipepixelate` for a pixel-block mosaic wipe. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to` without pixelation.
- During 0 < progress < 1 the whole frame is shown as flat pixel blocks: `pixel_frequency` 0.1..100 cells per frame width (20), `pixel_rel_width` 0.01..100 (1; >1 wide, <1 tall), `angle` -360..360 deg (0 = left-to-right, 90 vertical, 180 right-to-left), `seed` 0..1000 (0.23).
- `edge_width` 0.0138..4 (1): scatter half-band of block switch times around the wipe front (+/-0.25*edge_width in normalized span); 0.05 is nearly linear/crisp. `chunky` 0..10 (0): clusters the random block ordering.
- Presets: start, quarter, half, crisp, chunky, wide_pixels, fine_tall, vertical, reverse, full.
- Limits: single-pass direct shader; blocks take nearest samples of the chosen clip at the block center (no per-pixel blend); no border/glow/opacity controls are documented for this effect.
