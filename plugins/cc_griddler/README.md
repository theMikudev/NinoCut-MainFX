# CC Griddler

NinoCut MainFX effect `com.themikudev.mainfx.cc_griddler` (After Effects 27.0.1 Distort, Cycore CC Griddler, catalog `fx-native-cc-griddler`).

CC Griddler cuts a layer into square tiles of Tile Size and rotates and scales each tile in place around its own center. Horizontal Scale and Vertical Scale resize or mirror the cut content inside each tile, Rotation spins the tiles, and Cut Tiles (on by default) clips each tile to its normal square so rotated or scaled-down tiles leave transparent gaps. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut definition)

Adobe documents the controls qualitatively (Tile Size sets the actual tile size, smaller sizes create more tiles; scales at 100 fill tiles with the cut source content; at 50 the content is scaled down in the center of each tile leaving the rest transparent; -100 is the mirrored equivalent of 100; Cut Tiles on renders tiles only at normal size leaving gaps when rotated or scaled down) but not the mapping. NinoCut uses this per-tile inverse mapping (pixel centers at integer coordinates, y down):

- Let `T = clamp(Tile Size, 2, 2048)` pixels, `sx = Horizontal Scale / 100`, `sy = Vertical Scale / 100`, `rot = radians(Rotation)`.
- **Tile cell:** the grid is anchored at the layer top-left. Cell indices `i = floor(x / T)`, `j = floor(y / T)`; tile center `C = ((i + 0.5) * T - 0.5, (j + 0.5) * T - 0.5)` so that a full tile spans its cell pixel centers symmetrically and a single tile equal to the frame matches the layer exactly. Partial cells at the right/bottom frame edges use the same center formula.
- **Inverse rotation:** tile-local offset `u = (x, y) - C`; un-rotated tile coordinates `v = (cos(rot) * u.x + sin(rot) * u.y, -sin(rot) * u.x + cos(rot) * u.y)` (`R(-rot) u`).
- **Inverse scale:** source coordinate `q = C + (v.x / sx, v.y / sy)`. Forward, this maps the cut source square around C to an output square scaled by (sx, sy) and rotated by rot. Negative scales mirror the content around C; -100 gives the exact mirror image of 100.
- **Cut Tiles on (default):** the pixel is visible only while its source sample stays inside the cut square: `|q.x - C.x| <= T / 2` and `|q.y - C.y| <= T / 2`. Everything else is transparent `(0, 0, 0, 0)`. This produces the documented transparent gaps: scaling down to 50% shrinks the tile content into the center of its cell; rotating leaves transparent triangular gaps in the cell corners; scaled-up or rotated protrusions never spill into neighboring cells because every pixel is computed from its own cell's tile.
- **Cut Tiles off:** the cut-square test is skipped; pixels sample whatever source lies at q, including content outside their own cut square. In particular, scale 50 with no rotation magnifies the layer 2x around every tile center to fill the cell, and rotation rotates the whole layer locally around each tile center with no gaps.
- **Sampling:** bilinear source lookup, clamped to the layer; pixels whose q leaves the layer bounds `[0, W-1] x [0, H-1]` are transparent. Scales with `|s| < 0.0005` are treated as degenerate and output transparent.
- At Horizontal Scale = Vertical Scale = 100, Rotation = 0, the mapping is the identity regardless of Cut Tiles.

## Defaults and NinoCut choices

Adobe does not document numeric defaults or ranges beyond Cut Tiles being on. NinoCut defaults: Horizontal Scale 100%, Vertical Scale 100%, Tile Size 32 px, Rotation 0 degrees, Cut Tiles on. Ranges: scales -400..400%, Tile Size 2..2048 px, Rotation -1440..1440 degrees.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| horizontal_scale | float | 100 | -400..400 (percent) | Horizontal scaling of the tile content. 100 = full size; 50 scales the cut tile content down to half size around each tile center leaving the rest of the tile transparent; negative values mirror and scale (-100 is the mirrored equivalent of 100). |
| vertical_scale | float | 100 | -400..400 (percent) | Vertical scaling of the tile content. 100 = full size; 50 scales down around each tile center; negative values mirror and scale (-100 is the mirrored equivalent of 100). |
| tile_size | float | 32 | 2..2048 (pixels) | Actual size in pixels of each square tile; smaller values produce more tiles, larger values produce fewer. The tile grid is anchored at the layer top-left corner. |
| rotation | float | 0 | -1440..1440 (degrees) | Rotates every tile in place around its own center, in degrees (positive = clockwise on screen). |
| cut_tiles | bool | true | bool | When on (default), each tile renders only its normal tile square: rotated tiles leave transparent gaps in the cell corners and scaled-down tiles shrink inside their cell; content never spills into neighboring cells. When off, tiles sample beyond their cut square and fill their whole cell with magnified/rotated content (transparent gaps disappear). |

## Limits and edge cases

- One cell lookup, one rotation and one bilinear source sample per pixel (closed form, no loops).
- Tile Size is in layer pixels, so the tile count scales with layer resolution; use presets with tile sizes matched to the layer if you need a fixed grid count.
- With Cut Tiles off and negative or very small scales, content mirrors/magnifies around each tile center and is clipped only by the layer bounds.
- No prefiltering/mip-mapping: very strong scale-up aliases in the usual bilinear way. Alpha is transformed together with premultiplied RGB.

## Presets

- **identity**: Full-size, unrotated tiles with Cut Tiles on: identical to the source layer.
- **spin_15**: Every tile rotated 15 degrees in place, clipped to its tile square (gaps at corners).
- **spin_45**: Tiles rotated 45 degrees, smaller 16 px grid.
- **shrink_70**: Tile content scaled to 70% in the center of each tile, Cut Tiles on.
- **flip_horizontal**: Horizontal Scale -100 mirrors every tile horizontally.
- **mirror_both_rotated**: Both scales -100 (each tile mirrored on both axes) and 30 degrees rotation.
- **uncut_spin_20**: Cut Tiles off: 20 degree per-tile rotation with no gaps; tiles sample past their cut square to fill each cell.
- **uncut_zoom**: Cut Tiles off with 50% scale: each cell shows a 2x magnified view of the layer around its own tile center.
