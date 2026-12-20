---
name: mainfx-sapphire-wipediffuse
description: mainfx-sapphire-wipediffuse usage notes for the NinoCut MainFX suite.
---

# WipeDiffuse

Use `com.themikudev.mainfx.sapphire_wipediffuse` for a pixel-diffused directional wipe. Required input: `--effect-input to=<image>` (source = foreground, `to` = background).

- `progress` 0..1 (NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to`.
- `angle` -360..360 deg (0; from the right), `edge_width` 0.0138..4 (1.4; transition-area width and block-order jitter span), `diffuse_amount` 0..4 (0.4; block cell = max(1, amount*width/80) px, 0 = no pixelation). Block size depends on frame width.
- `wrap_x`, `wrap_y`: No|Tile|Reflect (both default Reflect). `crop_top`/`crop_bottom`/`crop_left`/`crop_right` 0..0.45 frame fractions (0). Wrap No paints transparent black outside the cropped region; Tile/Reflect fill it.
- No border/glow/opacity params (Sapphire documents none for WipeDiffuse).
- Presets: start, soft_front_quarter, diffuse_half, diagonal_half, heavy_diffuse, fine_diffuse, crisp_quarter, crop_tile, crop_reflect_no, reverse, three_quarter, full.
- Limits: single-pass direct shader; deterministic hash block order; nearest sampling only (1 RGBA tap/pixel); square pixel-aligned blocks; fuel-light, safe under SDK 1.8.0 limits.
