# Motion Tile

NinoCut MainFX effect `com.themikudev.mainfx.motion_tile` (After Effects 27.0.1 Stylize, catalog `fx-native-motion-tile`).

Motion Tile replicates the source layer across output tiles. Tile size, output window size, mirroring, phase and phase axis are adjustable.

## Formula (explicit NinoCut definition)

Adobe documents the controls but not the internal tiling formula or numeric defaults. NinoCut uses this deterministic model (screen pixels, y down, pixel centers at integer coordinates, normalized Tile Center [0.5,0.5] = layer center):

- **Geometry**: center `C = (tile_center.x * width, tile_center.y * height)`; tile size `tw = width * tile_width/100`, `th = height * tile_height/100`; output window `ow = width * output_width/100`, `oh = height * output_height/100`.
- **Output window**: pixels with `|x - Cx| <= ow/2` and `|y - Cy| <= oh/2` are tiled; all other pixels are transparent black (premultiplied 0). Because NinoCut outputs keep the source dimensions, Output Width/Height act as a centered crop/window clipped to the layer: 50% keeps only the central half tiled, 200% extends the tiled pattern past the frame (the visible buffer is still width x height).
- **Phase**: fraction `p = phase/360` (-360..360 degrees). Offset `offx = p * tw, offy = 0` when Horizontal Phase Shift is on, otherwise `offx = 0, offy = p * th`. 360 degrees shifts exactly one full tile (identity); with Mirror Edges on, 180 degrees shifts one mirrored repeat.
- **Cell mapping**: `u = (x - Cx + offx) / tw + 0.5`, `v = (y - Cy + offy) / th + 0.5`; cell index `(floor(u), floor(v))`; local tile coordinate `(fract(u), fract(v))`.
- **Mirror Edges off**: each cell uses local coordinates directly (repeating tiles with the same orientation). **On**: odd cells flip the axis (`fx = 1 - fx` when `mod(floor(u), 2) > 0.5`, same for y), so adjacent tiles are mirror images and at Phase 0 the layer edge mirrors into the surrounding cells.
- **Source sampling**: `sx = fx * width - 0.5`, `sy = fy * height - 0.5`, read with bilinear filtering and repeat wrapping (seamless tile borders). At defaults ([0.5,0.5], all 100%, Mirror off, Phase 0) `sx = x` and `sy = y` -> exact identity.
- **Alpha**: premultiplied RGBA (including alpha) is tiled together; pixels outside the output window are (0,0,0,0).
- **Limits**: Tile Width/Height 1..1000% (shader floors at 0.01% to avoid zero-size cells), Output Width/Height 0..1000% (0 yields an empty output), Phase clamped to -360..360 degrees. Tile Center may lie outside 0..1 to move the pattern origin off-layer. Cost: 4 bilinear source samples per pixel (cheap closed form).

NinoCut defaults are choices because Adobe does not publish numeric values: Tile Center [0.5,0.5], Tile Width/Height 100%, Output Width/Height 100%, Mirror Edges off, Phase 0, Horizontal Phase Shift off.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| tile_center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the main tile in normalized layer coordinates (0..1); [0.5,0.5] is the layer center. NinoCut normalizes Tile Center (AE uses pixel offsets from the layer center). |
| tile_width | float | 100 | 1..1000 (percent of layer) | Width of each tile as a percentage of the input layer width. |
| tile_height | float | 100 | 1..1000 (percent of layer) | Height of each tile as a percentage of the input layer height. |
| output_width | float | 100 | 0..1000 (percent of layer) | Width of the tiled output window as a percentage of the layer width, centered on Tile Center. The output buffer stays the source size; outside the window is transparent. |
| output_height | float | 100 | 0..1000 (percent of layer) | Height of the tiled output window as a percentage of the layer height, centered on Tile Center. The output buffer stays the source size; outside the window is transparent. |
| mirror_edges | bool | false | bool | Flip odd tiles horizontally/vertically so adjacent tiles become mirror images. With Phase 0 the layer edges mirror into the surrounding tiles. |
| phase | float | 0 | -360..360 (degrees) | Offsets the tile grid along the phase axis: 360 degrees equals one full tile vertically (default) or horizontally when Horizontal Phase Shift is on. |
| horizontal_phase_shift | bool | false | bool | Apply the Phase offset horizontally instead of vertically. |

## Presets

| Preset | Description |
| --- | --- |
| `mirror_2x2` | 2x2 mirrored tiles (Tile Width/Height 50%, Mirror Edges on). |
| `grid_3x3` | 3x3 repeating grid (Tile Width/Height 33.33%, Mirror Edges off). |
| `phase_half_mirror` | Mirrored 50% tiles shifted by half a tile (Phase 180 degrees vertical). |
| `horizontal_shift` | Repeating 50% tiles shifted 90 degrees (quarter tile) horizontally. |
| `center_window_half` | Mirrored 50% tiles inside a centered 50% output window; outside is transparent. |

## Notes and limitations

- Output format is RGBA8 with the source dimensions (`dimensions: same`); Output Width/Height never change the output buffer size in NinoCut.
- AE Motion Tile applies motion blur to animated placement when layer motion blur is enabled. NinoCut's DSL has no motion-blur input, so animated Phase/Tile Center is rendered sharp per frame.
- Animate `phase` with linear keyframes for a scrolling tiled background; 360 degrees returns to the identical pattern.
- Bilinear repeat sampling blends across the outermost half pixel at tile seams, which keeps tiles seamless.

## Build

`Build.exe --dir plugins\motion_tile --check --json` then `Build.exe --dir plugins\motion_tile --json`. License MIT. Original NinoCut DSL v3 implementation.
