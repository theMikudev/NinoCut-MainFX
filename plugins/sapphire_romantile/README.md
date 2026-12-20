# Sapphire RomanTile (Clean-Room)

Clean-room NinoCut MainFX v3 remake of the documented **Boris FX Sapphire 2027 – RomanTile** effect (Other Stylize), built from public research notes (documented controls, defaults and input descriptions) without copying vendor code. It builds a Roman-tile mosaic pattern based on the source clip, with jittered square/hexagonal tiles, bevel point-light shading, bumpy tile and grout texture, cracks along source edges, and an optional matte.

- Plugin id: `com.themikudev.mainfx.sapphire_romantile`
- Effect name: `Sapphire RomanTile`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` (premultiplied RGBA) and optional matte input **`matte`** (`role: matte`, `--effect-input matte=<png>`) defining the area that is tiled.

## Behavior

1. **Grid and shape.** Tile width is \(t_w = \max(\text{Tile Size},0.01)\cdot W\) pixels; row height is \(t_w\) for `Square` or \(0.866\,t_w\) for `Hexagon` (staggered rows offset by half a tile). The pattern is translated by Tile Shift. Each cell gets deterministic hashes (Seed) that offset its center by \((h-0.5)\cdot 0.65\cdot\text{Vary Shape}\), producing irregular tile shapes. Local tile coordinates \((u,v)\in[-1,1]^2\) give the edge distance \(d=\max(|u|,|v|)\) (Square) or \(d=\max(|v|,0.866|u|+0.5|v|)\) (Hexagon).
2. **Edge Attract.** Source luminance gradients are estimated with bilinear right/bottom neighbors. The grid lookup is shifted opposite to the gradient by \(g\cdot\text{Edge Attract}\cdot 0.35\,t\), biasing tile borders toward source edges.
3. **Tile palette.** Each tile's color is the bilinear source sample at the (jittered) tile center. Smooth Colors mixes it toward a quantized palette of \(1+7\cdot\text{Smooth Colors}\) levels.
4. **3D bevel lighting.** With edge width \(w_e=\max(0.08, 1-0.85\cdot\text{Edge Sharpness})\), a rim weight \(\operatorname{smoothstep}(1-w_e,1,d)\) tilts the tile normal outward near the edge: \(N\propto(u\cdot\text{rim}\cdot1.6, v\cdot\text{rim}\cdot1.6, 1)\). A point light at (Light Position \(\cdot\) frame size) with height Light Z (tile-width units) gives diffuse \(\delta=\max(N\cdot L,0)\). Tiles are shaded by \(1+\text{Tile Height}(\delta-0.45)\cdot1.4\cdot\text{Light Brightness}\) plus a light-colored highlight, and a bumpy value-noise texture (Tile Texture Freq/Roughness) modulates the tile brightness.
5. **Grout and cracks.** Grout covers the band around \(d=1\) of width \(\text{Grout Width}/2\) in tile units with an anti-aliased pixel-width edge; it is shaded from Grout Color with value noise (Grout Texture Freq/Roughness) and the tile light. A tile cracks when a hash falls below \(\text{Cracked Tiles}\cdot\text{edge strength}\cdot1.6\); the crack is a random line across the tile rendered as grout.
6. **Composite.** Background is source \(\cdot\) Bg Brightness. Inside the matte (optional `matte` input via Matte Use Luma/Alpha, inverted by Invert Matte; no matte input = whole frame), tiles are mixed over the background by Tile Opacity and grout by Grout Opacity; outside the matte only the background remains. Crop To Alpha weights the tile result by source alpha. Opacity modes: `Normal` unpremultiplies, processes straight, re-premultiplies and keeps source alpha; `As Premult` processes premultiplied RGB and keeps source alpha; `All Opaque` outputs alpha 1. `Show Light Position` is an on-screen widget toggle with no pixel effect.

## Parameters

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

## Alpha and color notes

- Output alpha equals source alpha (or 1 in `All Opaque`); `Normal` mode returns premultiplied RGB and fully transparent pixels stay 0.
- Tile centers sampled from the source are unpremultiplied; tiles overlapping transparent source regions read black as their palette color.

## Clean-room approximations and limits

- The official documentation lists controls, defaults and descriptions but not the internal algorithm. This clean-room model uses a jittered cell grid with a hexagonal edge metric (not a true Voronoi/hexagonal tessellation), gradient-warped Edge Attract, a fixed bevel normal profile, value-noise bump textures, hash-gated line cracks and palette quantization for Smooth Colors.
- Output alpha is always the source alpha; Crop To Alpha only changes how strongly tile/grout pixels are weighted by source alpha inside semi-transparent regions.
- Fuel: a single shader pass with no loops; per pixel it uses 2 bilinear neighbor taps for edge gradients, 1 bilinear tile-center tap, 2 value-noise calls (tile and grout bump), and closed-form shading. Tile lookup, lighting and crack branches are skipped/trivialized when their parameters are zero.
