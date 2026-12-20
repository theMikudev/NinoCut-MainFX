---
name: mainfx-sapphire-romantile
description: mainfx-sapphire-romantile usage notes for the NinoCut MainFX suite.
---

# Sapphire RomanTile

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_romantile` (effect name `Sapphire RomanTile`) builds a Roman mosaic tile pattern from the source clip, recreating the documented Boris FX Sapphire 2027 RomanTile controls.

## When to use

- Photo/video mosaics with square or hexagonal tiles (`tile_size`, `tile_shape`, `vary_shape`, `tile_shift`).
- Ancient cracked stone, glossy ceramic or fine gold-smalti looks via presets and `cracked_tiles`, `edge_attract`, `grout_*`, `light_*`, `tile_*`.
- Tiling only inside a matte region with `--effect-input matte=<png>` (`matte_use` Alpha/Luma, `invert_matte`).

## Key controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| tile_size | float | 0.5 | 0.01..4 | Width of an individual tile as a fraction of the frame width (0.5 = two tiles across; smaller = more tiles). |
| tile_shape | enum | Square | Square, Hexagon | Shape of the tiles: Square (four-sided grid) or Hexagon (six-sided staggered rows). |
| vary_shape | float | 0.2 | 0..1 | Tile shape variation: 0 gives regular tiles, 1 gives strongly randomized tile centers/shapes. |
| tile_shift | vec2 | [0, 0] | — | X/Y translation offset of the tile pattern in pixels. |
| tile_edge_sharpness | float | 0.9 | 0..1 | How sharp the 3D lighting rolls off at the tile edge: 1 = very sharp edge, lower = softer, more curved tile. |
| tile_texture_freq | float | 50 | 0..500 | Spatial frequency of the bumpy texture on the tiles (cycles across the frame width). |
| tile_roughness | float | 0.75 | 0..1 | Height/strength of the bumpy texture on the tiles. |
| tile_height | float | 0.5 | 0..8 | Strength of the 3D edge lighting on the tiles (0 disables the bevel/slope lighting). |
| tile_opacity | float | 0.9 | 0..1 | Opacity of the tiles: 0 shows the background source, 1 shows only the tiles. |
| cracked_tiles | float | 0 | 0..1 | Likelihood that a tile cracks along strong edges in the source (0 none, 0.5 only strong edges, 1 every tile with a detectable edge). |
| smooth_colors | float | 0.2 | 0..16 | Controls variation in the tile color palette: blends the tile-center color toward a coarser quantized palette (higher = smoother, fewer color steps). |
| edge_attract | float | 0.2 | 0..1 | Biases the tile grid/corners toward edges in the source by warping the grid lookup along the source luminance gradient. |
| grout_color | color | #666666 | — | Color of the grout between tiles (default 0.4, 0.4, 0.4 gray). |
| grout_width | float | 0.1 | 0..1 | Width of the grout between tiles as a fraction of the tile size (0 = hairline seam). |
| grout_texture_freq | float | 150 | 0..1000 | Spatial frequency of the bumpy texture in the grout. |
| grout_roughness | float | 0.5 | 0..1 | Height/strength of the bumpy texture in the grout. |
| grout_opacity | float | 1 | 0..1 | Opacity of the grout between tiles: 0 shows the background source, 1 shows only the grout. |
| light_position | vec2 | [0.9, 0.5] | — | X/Y position of the 3D point light in normalized frame coordinates (0..1). |
| light_brightness | float | 1 | 0..10 | Brightness of the 3D point light; 0 disables the light shading. |
| light_color | color | #808080 | — | Color of the 3D point light (default 0.5, 0.5, 0.5 gray). |
| light_z | float | 5 | 1..50 | Height of the light source above the tile plane in tile-width units (>= 1). |
| crop_to_alpha | bool | false | — | Crops the tile/grout contribution to the source alpha inside semi-transparent pixels. |
| bg_brightness | float | 1 | 0..1 | Scales the brightness of the background (source) before combining with the tiles. 0 gives only the tiled image over black. |
| invert_matte | bool | false | — | Inverts the optional matte so the effect applies to black matte areas. Ignored without a matte input. |
| matte_use | enum | Alpha | Luma, Alpha | Channel used from the optional matte input to define the tiled area: Luma = Rec.709 luminance of straight RGB, Alpha = matte alpha. |
| seed | float | 0.123 | 0..1000 | Seed for the deterministic per-tile random generator; different seeds give different tile variations, the same seed repeats exactly. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha handling. Normal: unpremultiply, process straight, re-premultiply, keep source alpha. As Premult: process premultiplied RGB directly and keep source alpha. All Opaque: treat RGB as straight opaque and output alpha 1. |
| show_light_position | bool | true | — | After Effects/Premiere on-screen widget toggle for Light Position; stored for compatibility, no pixel effect in NinoCut. |

## Presets

- **roman_default**: Documented defaults: 2x2 square tiles, 90% tile opacity, soft grout and a point light from the right.
- **hex_mosaic**: Smaller hexagonal mosaic tiles with stronger variation and thin grout.
- **cracked_ancient**: Worn cracked roman tiles with high edge attraction and rough grout.
- **glossy_tiles**: Small clean glossy tiles with sharp edges, bright light and minimal grout.
- **muted_stone**: Large muted stone tiles with reduced tile opacity blended over the source.
- **fine_gold_smalti**: Fine tesserae with quantized palette colors and a warm light.

## Examples

- Default look: `--effect-plugin com.themikudev.mainfx.sapphire_romantile`
- Hex mosaic: add `--effect-preset hex_mosaic`
- Cracked ancient tiles: add `--effect-preset cracked_ancient`
- Glossy small tiles: add `--effect-preset glossy_tiles`
- Matte region: `--effect-input matte=matte.png` with `matte_use` Alpha (default) or Luma.

## Notes

- Alpha: default `opacity` = Normal keeps premultiplied output; `All Opaque` outputs alpha 1.
- Runs in a single shader pass with no loops: 2 bilinear neighbor taps, 1 bilinear tile-center tap and 2 value-noise calls per pixel.
- Clean-room approximation: hexagonal tiles use staggered rows with a hexagonal edge metric rather than an exact hex tessellation; cracks are hash-gated random lines over strong source edges.
