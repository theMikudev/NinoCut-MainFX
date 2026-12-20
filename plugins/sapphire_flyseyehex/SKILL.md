---
name: mainfx-sapphire-sapphire-flyseyehex
description: mainfx-sapphire-sapphire-flyseyehex usage notes for the NinoCut MainFX suite.
---

# FlysEyeHex

Use com.themikudev.mainfx.sapphire_flyseyehex for a clean-room remake of the documented Boris FX Sapphire 2027 FlysEyeHex (hexagonal fly's-eye tiles). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Tile: tile_frequency (default 12, 0.1..64), tile_rel_height (default 1, 0.01..16), tile_shift (vec2 frame-width units, default [0,0]), tile_rotate (clockwise degrees, default 0), edge_softness (0..1, default 0).
- Inside: inside_zdist (default 2, 0..64; larger = zoom out inside each tile), inside_rotate (clockwise degrees, default 0), overall_zdist (default 1, -64..64; 1 neutral, 0 = identical tiles, larger = zoom out).
- Output: wrap (No, Tile, Reflect; default Reflect), filter (parity no-op: one nearest tap), opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true. mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. White uses the tiled result, black keeps the source.

## Presets

- `default_hex`, `soft_honeycomb`, `tall_cells`, `rotated_swarm`, `mirror_center`, `no_wrap_prism`.

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (filter 0); no passes or buffers. The documented Filter toggle is accepted but ignored.
- Early-out when inside_zdist=1, overall_zdist=1, inside_rotate is a multiple of 360 degrees, or active matte weight is 0: grid search and source sampling are skipped.
- Edge Softness is single-tap: near hexagon borders the mapped coordinate fades toward the original pixel across edge_softness*0.5 cell widths instead of blending neighbor tile samples.
- Hexagon geometry (pointy-top, sx = W/frequency, sy = sx*0.866*rel_height, 3x3 nearest-center search) and anchor F + (c-F)*overall_zdist are clean-room choices; Crop, Mocha tracking/masks, motion blur, OCIO and widgets are not implemented.
- Tip: edge_softness 0.2..0.5 hides hard hex borders; lower tile_frequency for larger, softer cells.
- Tip: overall_zdist 0 creates a honeycomb of identical center crops; tile_rotate rotates the whole honeycomb without changing the inside image orientation.
