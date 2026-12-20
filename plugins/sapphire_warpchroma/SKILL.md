---
name: mainfx-sapphire-warpchroma
description: mainfx-sapphire-warpchroma usage notes for the NinoCut MainFX suite.
---

# WarpChroma

Use `com.themikudev.mainfx.sapphire_warpchroma` for spectral chromatic warping: red follows the From zoom/rotate/shift, blue follows To, green follows their midpoint, weighted by Color1/2/3. Clean-room remake of Boris FX Sapphire 2027 WarpChroma (Warps & Shake). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Spectral transforms: from_z_dist (default 0.85, 0.001..64), from_rotate (-3600..3600), from_shift (vec2 frame units, default [0,0]); to_z_dist (default 1), to_rotate, to_shift; center (vec2 frame-width offset, default [0,0]); warp_amount (default 0.5, 0..8; 0 disables warp, Brightness still applies); brightness (default 1, 0..8).
- Spectrum: steps (int default 15, 3..100; parity no-op, always 3 taps), color1/color2/color3 (vec3 defaults [1,0,0]/[0,1,0]/[0,0,1]), white_balance (default off; per-channel normalization).
- Wrap/quality: wrap_x, wrap_y in No/Tile/Reflect (default No/No); filter is a no-op (nearest); opacity All Opaque / Normal / As Premult.
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0; 5-tap cross when >0), invert_mask. apply_mask: Post-effect (default) blends over source; Pre-effect multiplies by a nearest matte sample at the midpoint warped coordinate.

## Presets

- default_chroma, prism_spread, zoom_burst, spin_split, subtle_fringe, warm_cool_spectrum.

## Approximations and fuel

- Single shader; active no-mask path uses exactly 3 nearest source taps (From/mid/To); Post-effect matte adds 1 source tap; matte adds up to 5 taps.
- Steps is a no-op; three taps approximate the spectral path. Filter is a no-op. Early-outs for matte 0 and warp_amount 0.
- Crop, Mocha, motion blur, OCIO, widgets not implemented. Fuel linear in pixel count, HD-viable.
