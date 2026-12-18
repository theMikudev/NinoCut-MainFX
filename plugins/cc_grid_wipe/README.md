# CC Grid Wipe

NinoCut MainFX effect `com.themikudev.mainfx.cc_grid_wipe`, ported from After Effects 27.0.1 Transition -> Cycore -> CC Grid Wipe (catalog `fx-native-cc-grid-wipe`). Two-input transition: **source** is outgoing, **`to`** (`--effect-input to=<path>`) is the revealed underlying image.

## Behavior and formulas

- Progress `c = clamp(completion, 0, 100)/100`; with **Reverse Transition** `c = 1 - c`. So normally 0 = source only and 100 = `to` only; reversed, 0 = `to` and 100 = source. Endpoints are exact (`c <= 1e-6 -> mask 0`, `c >= 1 - 1e-6 -> mask 1`).
- **Grid**: translate pixel by `-Center` (Center in normalized frame coordinates `Center.x*width, Center.y*height`), rotate by `-Rotation` into grid space `(rx, ry)`. Square tile side `tile = max(width, height) / max(tiles, 1)`. Tile index `(floor(rx/tile), floor(ry/tile))`; the tile's distance is evaluated at its **center** `(gxc, gyc) = ((floor(rx/tile)+0.5)*tile, (floor(ry/tile)+0.5)*tile)`, so whole tiles switch together.
- **Shape distance `d`** (clamped 0..1) with `R = hypot(width/2, height/2)`:
  - **Doors**: `d = |gxc| / (width/2)` - two halves opening outward from the vertical center line of the rotated frame.
  - **Radial**: `d = hypot(gxc, gyc) / R` - ring expanding outward from the origin.
  - **Rectangle**: `d = max(|gxc|, |gyc|) / R` - axis-aligned (in rotated space) expanding box.
- **Border** `b = clamp(border, 0, 100)/100`:
  - `b = 0`: hard tiles, mask `= (c >= d) ? 1 : 0`.
  - `b > 0`: `mask = clamp((c*(1+b) - d) / b, 0, 1)`. Tiles cross a partial-opacity band of width `b` in normalized progress; a tile at distance `d` starts fading at `c = d/(1+b)` and completes at `c = (d+b)/(1+b)`, so every tile finishes exactly as `c` reaches 1.
- Output is the premultiplied RGBA mix `mix(source, to, mask)`.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image. |
| to | image | yes | Incoming image revealed by the grid wipe. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Completion percentage of the transition; animate 0..100. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized origin of the wipe (0..1 across frame; 0.5,0.5 is frame center). |
| rotation | float | 0 | -360..360 (degrees) | Rotates the entire grid wipe (tile grid and wipe shape), not individual squares. |
| border | float | 20 | 0..100 (percent) | Width of the partial-opacity transition band at the wipe front, as a fraction of normalized wipe progress. |
| tiles | int | 8 | 1..128 | Number of square tiles along the longer frame dimension. |
| shape | enum | "Radial" | Doors, Radial, Rectangle | Overall wipe shape: Doors splits into two parts, Radial wipes outward radially, Rectangle wipes as an expanding rectangle. |
| reverse_transition | bool | false | bool | Runs the transition in reverse: completion 0 shows to, completion 100 shows source. |

## Presets
- **radial_quarter**: 25% radial grid wipe opening from the center.
- **doors_half**: 50% doors wipe splitting outward from the center line.
- **rectangle_rotated**: 50% rotated rectangular grid wipe.
- **radial_reverse**: Halfway radial wipe running in reverse (starts on to).
- **full**: Fully revealed.

## Notes and limits
The CycoreFX HD 1.8.9 manual documents the controls and the three shapes but no numeric defaults, ranges, units or tile algorithm. NinoCut defaults are NinoCut choices: Completion 0, Center (0.5, 0.5), Rotation 0 deg, Border 20%, Tiles 8, Shape Radial. Tiles are square with side based on the longer frame dimension (1..128 tiles). Border is expressed as a fraction of normalized wipe progress 0..100%; Rotation and Center are animatable. Formula details and the center-distance tile quantization are NinoCut implementation choices. Sampling is one bilinear tap per channel on `to`; cost is closed-form per pixel.