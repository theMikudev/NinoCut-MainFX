---
name: mainfx-sapphire-warprepeat
description: mainfx-sapphire-warprepeat usage notes for the NinoCut MainFX suite.
---

# WarpRepeat

Use `com.themikudev.mainfx.sapphire_warprepeat` for repeating echo/trails of the source sampled along a From->To zoom/rotate/shift path, clean-room Sapphire 2027 WarpRepeat.

- Path: `steps` (2..12, default 3; docs 2..100 capped at 12), `center` (vec2 offset from frame center in frame-width units), `warp_amount` (0..8, default 1; 0 = unchanged), `exposure_bias` (0..1, default 0.5; 0 favors From, 1 favors To).
- From: `from_z_dist` (1.5; >1 zoom out), `from_rotate` (deg), `from_shift` (frame-width units). To: `to_z_dist` (1), `to_rotate` (deg), `to_shift`.
- Source: `wrap_x`/`wrap_y` No|Tile|Reflect (default No), `filter` (off = nearest, on = bilinear; approximation), crop `crop_top`/`crop_bottom`/`crop_left`/`crop_right` in pixels.
- Optional Matte: pass `--effect-input matte=<image>` (ignored when absent); `apply_mask` Post-effect (mix Result with Source; default) or Pre-effect (mask sampled per tap, single tap, no blur), `matte_use` Luma|Alpha, `blur_matte` (5-tap cross, post only), `invert_matte`.
- Output: `opacity` All Opaque|Normal|As Premult (default Normal).
- Presets: default_echo, spin_trail, shift_smear, zoom_rush, edge_fade_from, fast_three.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_warprepeat --effect-preset spin_trail` or `--effect-params '{"steps":4,"from_z_dist":1.6,"to_z_dist":1,"from_rotate":-8,"exposure_bias":0.4}'`.
- Limits: at most 12 source taps per pixel (4 channel samples each); Z Dist interpolates geometrically, rotate/shift linearly; exposure weights are normalized; Warp Amount 0 or identical identity From/To returns the source early.
