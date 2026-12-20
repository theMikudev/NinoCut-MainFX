---
name: mainfx-sapphire_wipebubble
description: mainfx-sapphire_wipebubble usage notes for the NinoCut MainFX suite.
---

# WipeBubble

Use `com.themikudev.mainfx.sapphire_wipebubble` for angled two-input wipes with a refractive bubble-warp transition band. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed; both clips are bubbled inside the band).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position.
- Wipe: `angle` -360..360 degrees (default 0 = left-to-right), `edge_width` 0.0138..4 frame-width fractions (default 1.4; the crossfade band width). Bubbles: `bubble_amount` 0..5 (default 0.5; peak shift = amount * 0.12 * frame width), `frequency` 0.1..50 (default 8), `frequency_rel_x` 0.01..100 (default 1), `octaves` int 1..10 (default 8; >8 costs extra fuel), `seed` 0..1000 (default 0.23).
- Wrap/crop: `wrap_x`/`wrap_y` enum No|Tile|Reflect (default Reflect), `crop_top`/`crop_bottom` (height fractions 0..0.49), `crop_left`/`crop_right` (width fractions 0..0.49). No wrap on a cropped border makes it transparent. `opacity`: All Opaque|Normal|As Premult.
- No border/glow controls exist in WipeBubble; fuel grows with octaves (2 noise2 per octave) plus 8 bilinear samples per pixel.
- Presets: start, quarter, half, gentle, strong_bubbles, diagonal, cropped_reflect, vertical, reverse, full.
- Limits: single-pass direct shader; two-field fractal noise bubble warp inside the moving band, manual Tile/Reflect crop-wrap folding, 8 bilinear samples/pixel; exact 0/1 early-outs return raw source/to.
