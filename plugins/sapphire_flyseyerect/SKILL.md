---
name: mainfx-sapphire-sapphire-flyseyerect
description: mainfx-sapphire-sapphire-flyseyerect usage notes for the NinoCut MainFX suite.
---

# FlysEyeRect

Use com.themikudev.mainfx.sapphire_flyseyerect for a clean-room remake of the documented Boris FX Sapphire 2027 FlysEyeRect (rectangular fly's-eye tiles). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Tile: tile_frequency (default 12, 0.1..64), tile_rel_height (default 1, 0.01..16), tile_shift (vec2 in frame-width units, default [0,0]).
- Inside: inside_zdist (default 2, 0..64; larger = zoom out inside each tile; 0 collapses to the tile anchor), inside_rotate (clockwise degrees, default 0), overall_zdist (default 1, -64..64; 1 neutral, 0 = identical tiles, larger = zoom out).
- Output: wrap (No, Tile, Reflect; default Reflect), filter (parity no-op, always single nearest tap), opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true (omitted optional inputs sample as zero). mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. White uses the tiled result, black keeps the source.

## Presets

- `default_rect`, `wide_grid`, `tall_windows`, `atlas_rotate`, `identical_centers`, `isolated_no_wrap`.

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (filter 0); no passes or buffers. The documented Filter toggle is accepted but ignored.
- Early-out when inside_zdist=1, overall_zdist=1, inside_rotate is a multiple of 360 degrees, or active matte weight is 0: mapping and source resampling are skipped.
- Optional matte adds at most 5 nearest matte taps (center plus +/-sigma cross) when use_mask is on; approximation of Gaussian Blur Mask.
- Geometry (rectangular grid, anchor interpolation F + (c-F)*overall_zdist, frame-width units) is a clean-room reconstruction; Crop, Mocha tracking/masks, motion blur, OCIO and widgets are not implemented.
- Tip: Overall Zdist 0 gives a wall of identical copies of the source center, matching the documented behavior; raise it above 1 to zoom the whole pattern out.
- Tip: Use No wrap for isolated tile silhouettes on transparent black; Tile or Reflect keeps the frame filled.
