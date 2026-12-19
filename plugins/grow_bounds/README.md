# Grow Bounds (native After Effects effect)

NinoCut MainFX effect `com.themikudev.mainfx.grow_bounds` (catalog id `fx-native-grow-bounds`).

Clean-room remake of Adobe After Effects 27.0.1 Utility > Grow Bounds. Adobe documents only that "the number of pixels you specify increases the height and width of the layer buffer, giving the following effect a larger area to work with" (most useful before effects such as Drop Shadow on Collapse Transformations / Continuously Rasterize layers, whose buffer is otherwise clipped to the composition). Native control names, defaults, ranges and keyframability are not documented, so this plugin exposes clean-room controls and math below and uses the SDK 1.7.0 custom-sized output block to actually grow the rendered frame and report the bounds origin.

## Output size and bounds (clean-room formulas)

Let `W`, `H` be the source width/height and `P = pixels` (integer, 0..4096).

- `output width  = W + 2*P` (rounded to nearest integer by the host)
- `output height = H + 2*P`
- `offset_x = origin_x` and `offset_y = origin_y` (descriptor bounds origin) from `anchor`:

| anchor | offset_x | offset_y | Added border |
| --- | --- | --- | --- |
| Center (default) | P | P | P on all four sides |
| Top Left | 0 | 0 | right and bottom |
| Top Right | 2*P | 0 | left and bottom |
| Bottom Left | 0 | 2*P | right and top |
| Bottom Right | 2*P | 2*P | left and top |

Source pixel `(sx, sy)` lands at output `(sx + offset_x, sy + offset_y)`; equivalently the shader maps output pixel `(x, y)` to source coordinate `(x - origin_x, y - origin_y)`.

## Edge Mode (border fill)

For each output pixel the folded source coordinate is chosen as:

- **Transparent** (default): in-bounds pixels copy the source; added pixels are premultiplied transparent `(0,0,0,0)`, matching an empty grown layer buffer. No extra samples.
- **Clamp**: replicate the nearest source pixel, `cx = clamp(sx, 0, W-1)`, `cy = clamp(sy, 0, H-1)`.
- **Mirror**: reflect without duplicating the edge pixel. With `Rx = max(2*W - 2, 1)`, `mx = mod(sx, Rx)`, `cx = mx <= W-1 ? mx : Rx - mx` (0 when `W == 1`); same for y with `Ry = max(2*H - 2, 1)`. For example the pixel just left of the source (sx = -1) samples column 1, the pixel just right (sx = W) samples column W-2.
- **Repeat**: tile, `cx = mod(sx, W)`, `cy = mod(sy, H)` (floor modulo, so sx = -1 samples column W-1).

Non-transparent modes sample `source` with nearest filtering at the folded integer coordinate (4 samples per pixel, one per channel). All modes copy premultiplied RGBA, so premultiplication and alpha are preserved.

## Parameters

| Name | Type | Default | Range | Animatable | Description |
| --- | --- | --- | --- | --- | --- |
| pixels | int | 20 | 0..4096 px | yes | Pixels added to each side; size grows by 2*pixels per axis. Default 20 is a clean-room choice. |
| anchor | enum | Center | Center, Top Left, Top Right, Bottom Left, Bottom Right | no | Distribution of the added border / bounds origin. |
| edge_mode | enum | Transparent | Transparent, Clamp, Mirror, Repeat | no | Fill of the added border. |

## Presets

| Preset | pixels | anchor | edge_mode | Result on 64x64 source |
| --- | --- | --- | --- | --- |
| subtle_20 | 20 | Center | Transparent | 104x104, origin (20,20) |
| medium_100 | 100 | Center | Transparent | 264x264, origin (100,100) |
| large_300 | 300 | Center | Transparent | 664x664, origin (300,300) |
| no_grow | 0 | Center | Transparent | 64x64, origin (0,0), pixel-identical no-op |
| clamp_edges | 48 | Center | Clamp | 160x160, origin (48,48), replicated edges |
| mirror_edges | 48 | Bottom Right | Mirror | 160x160, origin (96,96), mirrored border |
| repeat_edges | 32 | Top Left | Repeat | 128x128, origin (0,0), tiled right/bottom |
| bottom_left_anchor | 32 | Bottom Left | Transparent | 128x128, origin (0,64), added area right/top |

## Limits, approximations and host behavior

- Fuel: at most 4 nearest samples per output pixel; no loops, passes, buffers, state or extra inputs. Image fuel limit is 200M per frame.
- Output must stay within host limits: each dimension 1..=16384 and output <= 256 MiB. With a 64x64 source the max dimension cap is reached at pixels = 8160, so the parameter range 0..4096 always fits; larger sources can exceed 16384 and then the host rejects the render.
- Custom-sized output is declared as `{"formats":["rgba8"],"dimensions":"custom"}`. CLI single-frame PNG/JPEG/WebP files contain the full output frame at output dimensions; `EffectOutput.bounds` carries `(offset_x, offset_y)` programmatically and is not embedded in encoded files.
- Multi-frame GIF/WebM/MP4 require identical final dimensions on every frame; animating `pixels` across frames in a sequence changes frame size and fails with typed `invalid_state`. Keep `pixels` static for sequences.
- Node plugin effects reject custom-sized output that changes the region dimensions, so this plugin is intended for post-render `--effect-plugin` use (not `node plugin-effect add`).
- Adobe notes the native effect is mainly needed for effects that do not compensate layer size themselves; it only affects the effect directly following it in the AE stack, a stack concept NinoCut's single-plugin render does not have. The approximation is that the grown frame is returned directly, with optional border filling beyond the native transparent buffer.

## Build

`Build.exe --dir plugins\grow_bounds --check --json` then `Build.exe --dir plugins\grow_bounds --json`.

License MIT. Original NinoCut DSL v3 implementation from public research notes; no third-party assets or source code.
