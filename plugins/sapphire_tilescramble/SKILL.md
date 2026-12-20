---
name: mainfx-sapphire-sapphire-tilescramble
description: mainfx-sapphire-sapphire-tilescramble usage notes for the NinoCut MainFX suite.
---

# TileScramble

Use com.themikudev.mainfx.sapphire_tilescramble for a clean-room remake of the documented Boris FX Sapphire 2027 TileScramble (per-tile random mirror shift). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Scramble: scramble_speed (default 0.1, -8..8; 0 = original image), scramble_rel_x (default 1, 0..8; 0 = only vertical scrambling), scramble_rel_y (default 1, 0..8; 0 = only horizontal scrambling), rotate_warp_dir (clockwise degrees, default 0), seed (default 0.123, 0..1000).
- Tiles: tiles (default 10, 1..256 rounded), tile_rel_width and tile_rel_height (default 1, 0.01..16, relative to width/tiles), tile_shift (vec2 frame-width units, default [0,0]; moves boundaries only), z_dist (default 1, 0.01..64; larger = zoom out per tile).
- Output: wrap (No, Tile, Reflect; default No), filter (parity no-op: one nearest tap; docs default off), opacity (All Opaque, Normal, As Premult; default Normal).
- Matte: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0, single tap or fixed 5-tap cross), invert_mask. Gray values scale the per-tile warp amplitude (coordinate interpolation); black leaves the source untouched.

## Presets

- `default_scramble`, `horizontal_shear`, `vertical_shear`, `rotated_mirrors`, `tile_zoom_wrap`, `reflected_shift`.

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (filter 0); no passes or buffers. The documented Filter toggle is accepted but ignored.
- Early-out when scramble_speed=0 and z_dist=1, or active matte weight is 0: tile lookup, hashing and source resampling are skipped.
- Optional matte scales warp amplitude (coordinate interpolation), adding at most 5 nearest matte taps when use_mask is on; blur_mask default 0 = single tap.
- Deterministic per-tile shift uses two hash2 calls on the tile index and seed; shift magnitude is scaled by one base tile width. Tile Shift moves only boundaries. Geometry, RNG and warp equations are clean-room reconstructions; Crop, Mocha tracking/masks, motion blur, OCIO and widgets are not implemented.
- Tip: Use Wrap No (default) for the classic isolated mirror-tile look on transparent black, or Tile/Reflect when Z Dist > 1 or Scramble Speed is large so tiles stay filled.
- Tip: Animate rotate_warp_dir or seed to rotate/reroll the tile directions; scramble_rel_y 0 gives pure horizontal shear, scramble_rel_x 0 pure vertical.
