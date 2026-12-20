---
name: mainfx-sapphire-sapphire-flyseyecircles
description: mainfx-sapphire-sapphire-flyseyecircles usage notes for the NinoCut MainFX suite.
---

# FlysEyeCircles

Use com.themikudev.mainfx.sapphire_flyseyecircles for a clean-room remake of the documented Boris FX Sapphire 2027 FlysEyeCircles (circular fly's-eye tiles). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Tile: tile_frequency (default 12, 0.1..64), tile_rel_height (default 1, 0.01..16), tile_shift (vec2 frame-width units, default [0,0]), circle_overlap (Ave, Screen, Max, Min, Mult; default Ave), circle_radius (default 1, 0..1), edge_softness (default 0, 0..1).
- Inside: inside_zdist (default 2, 0..64; larger = zoom out inside each circle), inside_rotate (clockwise degrees, default 0), overall_zdist (default 1, -64..64; 1 neutral, 0 = identical tiles, larger = zoom out).
- Output: wrap (No, Tile, Reflect; default Reflect), filter (parity no-op: one nearest tap), opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. White uses the combined circle result, black keeps the source.

## Presets

- `default_circles`, `soft_lenses`, `screen_pebbles`, `dark_minimum`, `multiply_tiles`, `offset_zoom`.

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (filter 0); overlap modes combine coverage weights and mapped coordinates from a constant 3x3 circle neighborhood, then take one sample at the combined coordinate (true multi-sample overlap blending is approximated).
- Empty gaps: transparent black for Ave, opaque black for Screen/Max, opaque white for Min/Mult. Base circle radius is 0.75*max(cell_w, cell_h)*circle_radius.
- Early-out when inside_zdist=1, overall_zdist=1, inside_rotate is a multiple of 360 degrees, circle_radius=1, edge_softness=0, or active matte weight is 0.
- Optional matte adds at most 5 nearest matte taps (center plus +/-sigma cross) when use_mask is on. Lattice geometry, soft-edge curve and combine formulas are clean-room reconstructions; Crop, Mocha tracking/masks, motion blur, OCIO and widgets are not implemented.
- Tip: circle_radius 0.7..0.95 opens gaps that take the mode-specific empty color (transparent/black for Ave/Screen/Max, white for Min/Mult); keep edge_softness moderate to avoid the 3x3 search limit.
- Tip: Overall Zdist 0 produces identical center crops in every circle; overall_zdist > 1 makes each circle look farther outward.
