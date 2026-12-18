# CC RepeTile

NinoCut MainFX effect `com.themikudev.mainfx.cc_repetile` (After Effects 27.0.1 Stylize, Cycore CC RepeTile, catalog `fx-native-cc-repetile`).

CC RepeTile uses the source layer as a tile and repeats it horizontally and vertically. **Expand Right, Left, Down, Up** set the expansion extents in layer pixels, **Tiling** selects one of the sixteen documented repetition patterns, and **Blend Borders (Supervised)** cross-fades pixels along tile edges. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Frame-fit adaptation (AE bounds expansion vs fixed NinoCut frame)

In After Effects the expansion grows the layer bounds beyond the composition. NinoCut's output must stay the same `W x H` frame, so NinoCut lays out the full **expanded tiled canvas** of size `CW = W + Expand Right + Expand Left`, `CH = H + Expand Down + Expand Up` (the original tile occupies `[0, W) x [0, H)`, the left/up expansions occupy negative canvas coordinates) and then uniformly **fits (contains) and centers** that canvas inside the same frame:

- `s = min(W / CW, H / CH)` (s = 1 with no expansion)
- `px = (x - (W - 1)/2) / s + (W - 1 + ER - EL)/2`, `py = (y - (H - 1)/2) / s + (H - 1 + ED - EU)/2`
- Tile index `tx = floor((px + 0.5) / W)`, `ty = floor((py + 0.5) / H)`; tile-local pixel coordinates `lx = px - tx*W`, `ly = py - ty*H` (pixel centers 0..W-1).
- Pixels of the frame that fall outside the expanded canvas (only possible when the aspect ratios differ) are transparent premultiplied zero. Expansion extents therefore stay visible inside the fixed frame and are clipped to it.

The documented AE example (150 x 150 source, Expand Right 600, Expand Up 300) gives 4 tile columns to the right and 2 tile rows upward in the expanded canvas; NinoCut fits that 750 x 450 canvas into the frame. With all expansions 0 the mapping is the exact identity.

## Tiling formulas (all sixteen documented options)

Let `(tx, ty)` be the tile index, `(lx, ly)` its local pixel coordinates, `mid = ((W-1)/2, (H-1)/2)`, centered `(cx, cy) = (lx - (W-1)/2, ly - (H-1)/2)`, and parity `p = mod(tx + ty, 2)`. Rotated modes use centered coordinates with repeat-wrapped bilinear sampling; mirror modes use `W - 1 - lx` / `H - 1 - ly`.

- **Repeat**: `(sx, sy) = (lx, ly)` (orientation maintained).
- **Checker Flip H**: if `p = 1`, `sx = W - 1 - lx`.
- **Checker Flip V**: if `p = 1`, `sy = H - 1 - ly`.
- **Unfold**: mirror per axis parity — if `mod(tx, 2) = 1` flip x, if `mod(ty, 2) = 1` flip y (mirror fold-out across every edge).
- **Checker 180**: if `p = 1`, `sx = W - 1 - lx`, `sy = H - 1 - ly`.
- **Checker Flip 45**: if `p = 1`, transpose normalized local coordinates: `u = (lx + 0.5)/W`, `v = (ly + 0.5)/H`, `sx = v*W - 0.5`, `sy = u*H - 0.5` (diagonal mirror).
- **Checker 90 CW**: if `p = 1`, rotate 90 degrees clockwise: `(rx, ry) = (-cy, cx)`, sample at `mid + (rx, ry)`.
- **Checker 90 CCW**: if `p = 1`, rotate 90 degrees counter-clockwise: `(rx, ry) = (cy, -cx)`, sample at `mid + (rx, ry)`.
- **Rosette**: tile centers offset from the canvas center `(dtx, dty) = (tx*W - (ER - EL)/2, ty*H - (ED - EU)/2)`; rotate the tile content by `a = atan2(dty, dtx)`: `(rx, ry) = (cx*cos a - cy*sin a, cx*sin a + cy*cos a)`.
- **Random**: per-tile state `h = floor(hash2(tx*1.731 + 7.3, ty*2.117 + 11.9) * 8)`; low 2 bits select a 0/90/180/270-degree rotation, `h >= 4` mirrors x first. Deterministic across renders.
- **None**: only tile `(0, 0)` is shown; every other tile is transparent. Border blending disabled (documented).
- **Turn CW**: `k = mod(tx + ty, 4)` quarter-turns clockwise (k=1: `(-cy, cx)`, k=2: negate, k=3: `(cy, -cx)`).
- **Turn CCW**: `k = mod(tx + ty, 4)` quarter-turns counter-clockwise (k=1: `(cy, -cx)`, k=2: negate, k=3: `(-cy, cx)`).
- **Twist**: rotate each tile by `(tx - ty) * 45 degrees` using the standard 2D rotation matrix.
- **Slide**: sample at `(lx + mod(tx*0.5, 1)*W, ly + mod(ty*0.5, 1)*H)` with repeat wrap (half-tile slide per step). Border blending disabled (documented).
- **Brick**: `sx = lx + mod(ty, 2) * W/2`, `sy = ly` with repeat wrap (odd rows shifted half a tile).

All tiles are sampled bilinearly with repeat wrapping (`filter = 1, wrap = 1`), so 90-degree rotations are exact on square layers and wrap seamlessly at tile borders on non-square layers.

## Blend Borders (Supervised)

Let `B = min(Blend Borders, 0.5 * min(W, H))` and `d = min(lx + 0.5, W - 0.5 - lx, ly + 0.5, H - 0.5 - ly)` be the distance in pixels to the nearest tile edge. For `B > 0` and Tiling not Unfold/None/Slide, the sample is cross-faded toward the half-tile-offset content `source(sx + W/2, sy + H/2)` (repeat wrapped): `out = mix(halfOffsetSample, baseSample, smoothstep(0, 1, clamp(d / B, 0, 1)))`. Because both sides of every seam fade toward the same shifted content, the tile edge becomes continuous and nearly any tile appears seamless. Blend Borders is disabled for Unfold, None and Slide as documented.

## Defaults and NinoCut choices

Adobe does not document numeric defaults. NinoCut defaults: **Expand Right/Left/Down/Up 0 px** (identity out of the box), **Tiling Repeat**, **Blend Borders 0 px**. Ranges: expansions 0..4096 px (integers), Blend Borders 0..2000 px (effectively clamped to half the smaller frame dimension). The contain-fit frame adaptation is a NinoCut choice required by the fixed output frame; the original tile stays centered and unscaled when no expansion is set.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| expand_right | int | 0 | 0..4096 (pixels) | Repeats the source tile this many pixels beyond its right edge (layer pixels). |
| expand_left | int | 0 | 0..4096 (pixels) | Repeats the source tile this many pixels beyond its left edge (layer pixels). |
| expand_down | int | 0 | 0..4096 (pixels) | Repeats the source tile this many pixels beyond its bottom edge (layer pixels). |
| expand_up | int | 0 | 0..4096 (pixels) | Repeats the source tile this many pixels beyond its top edge (layer pixels). |
| tiling | enum | "Repeat" | Repeat, Checker Flip H, Checker Flip V, Unfold, Checker 180, Checker Flip 45, Checker 90 CW, Checker 90 CCW, Rosette, Random, None, Turn CW, Turn CCW, Twist, Slide, Brick | Method by which the source layer is repeated (all sixteen documented AE options; see README for each orientation formula). |
| blend_borders | float | 0 | 0..2000 (pixels) | Width of the tile-edge border where pixels are cross-faded toward the half-tile-offset content to hide seams. Disabled for Unfold, None and Slide (documented). |

## Inputs

None (uses `source` only).

## Presets

- **identity**: No expansion, Repeat: exact original layer.
- **repeat_3x3**: 64 px expansion in every direction: expanded 3x3 tiled canvas fitted into the 64 px frame.
- **checker_flip_h**: Checker Flip H: horizontal mirror on odd checker tiles.
- **checker_flip_v**: Checker Flip V: vertical mirror on odd checker tiles.
- **unfold**: Unfold: mirrored copies across every tile edge (border blending disabled).
- **checker_180**: Checker 180: 180-degree rotation on odd checker tiles.
- **checker_flip_45**: Checker Flip 45: diagonal transpose mirror on odd checker tiles.
- **checker_90_cw**: Checker 90 CW: 90-degree clockwise quarter-turn on odd checker tiles.
- **checker_90_ccw**: Checker 90 CCW: 90-degree counter-clockwise quarter-turn on odd checker tiles.
- **rosette**: Rosette: each tile is rotated to face outward from the canvas center.
- **random**: Random: deterministic per-tile orientation chosen from 8 random flip/rotation states.
- **none**: None: only the original tile is shown; expanded area is transparent.
- **turn_cw**: Turn CW: tiles rotate 90 degrees clockwise in sequence along the diagonal.
- **turn_ccw**: Turn CCW: tiles rotate 90 degrees counter-clockwise in sequence along the diagonal.
- **twist**: Twist: each diagonal tile step adds a 45-degree rotation.
- **slide**: Slide: each tile slides the source by half a tile per step (border blending disabled).
- **brick**: Brick: odd rows are shifted by half a tile.
- **blend_borders**: Repeat tiling with 12 px Blend Borders cross-fading along tile edges.
- **expand_right_only**: 128 px expansion to the right only (checkerboard), showing the contained fit and transparent outside.

## Limits and edge cases

- The Cycore orientation/blending algorithms are undocumented; the formulas above are NinoCut's explicit reconstruction of all sixteen documented Tiling names.
- AE's layer-bounds growth is not representable in a fixed frame; the expanded canvas is uniformly fitted and centered instead, and anything outside it is transparent.
- Rotated modes (Checker 90 CW/CCW, Rosette, Random, Turn CW/CCW, Twist) rotate centered content; non-square layers wrap around the frame edge rather than being stretched.
- Cost per pixel: one bilinear wrapped source lookup, plus a second bilinear lookup only when Blend Borders > 0 and enabled. No loops, no passes.
