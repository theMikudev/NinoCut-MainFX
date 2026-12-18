# CC HexTile

NinoCut MainFX effect `com.themikudev.mainfx.cc_hextile` (After Effects 27.0.1 Stylize, Cycore CC HexTile, catalog `fx-native-cc-hextile`).

CC HexTile repeats the source layer as a hexagonal honeycomb pattern. **Render** selects Tile, Fold Aligned or Fold Seamlessly; **Radius** sets tile size; **Center** and **Lock Center Tile** place the pattern origin; **Rotate** turns the pattern; **Smearing** pulls the source toward the effect center so each tile renders a different portion of the source. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut definition)

Let `W, H` be the frame size, `R = clamp(Radius, 0.02, 1) * min(W, H)` the hexagon circumradius, and `C = (cx, cy)` the effective pattern origin: `(0.5*W, 0.5*H)` when Lock Center Tile is on, otherwise `(Center.x * W, Center.y * H)`. Let `theta = radians(Rotate)`.

1. Pixel offset from the origin, inverse-rotated into pattern space: `rx = dx*cos(theta) + dy*sin(theta)`, `ry = -dx*sin(theta) + dy*cos(theta)` with `(dx, dy) = (x - cx, y - cy)`.
2. Pointy-top axial inverse mapping: `q = (sqrt(3)/3 * rx - 1/3 * ry) / R`, `r = (2/3 * ry) / R`, `s = -q - r`. Cube rounding picks the nearest hex cell `(rq, rr)` (round each, fix the component with the largest rounding error).
3. Cell center in pattern space: `ccx = sqrt(3) * R * (rq + rr/2)`, `ccy = 1.5 * R * rr`. Local offset `l = (rx - ccx, ry - ccy)`.
4. Cell center rotated back to layer space: `cwx = ccx*cos(theta) - ccy*sin(theta)`, `cwy = ccx*sin(theta) + ccy*cos(theta)`. Smear factor `sm = clamp(Smearing, 0, 100) / 100`.
5. Sample offset in layer space:
   - **Tile**: `u = rotBack(l)`; sample coordinate `C + u + cw * sm`.
   - **Fold Aligned**: fold the local angle into a 60-degree mirror wedge, `a = mod(atan2(ly, lx) + pi/6, pi/3) - pi/6`, radius `rho = hypot(lx, ly)`, folded `f = rho * (cos a, sin a)`; `u = rotBack(f)`; sample coordinate `C + u + cw * sm`.
   - **Fold Seamlessly**: same fold, scaled by `(0.5 * min(W, H)) / R` so a hexagon's fold spans half the short side of the frame; sample coordinate `C + rotBack(f * scale) + cw * sm`.
6. Sample the source bilinearly (filter 1) with clamped edges at the computed coordinate.

At Radius small the hexagons are small and every Tile shows a small central crop; larger Radius makes bigger hexagons that contain a larger portion of the source. With Smearing 0 all tiles show the same central portion; with Smearing > 0 each cell adds its own center offset so tiles show different source regions. Fold modes mirror across hexagon fold axes so neighboring tiles join as reflections.

## Defaults and NinoCut choices

Adobe does not document numeric defaults. NinoCut defaults: **Render Tile**, **Radius 0.25** (normalized to min(W, H); range 0.02..1.0), **Center [0.5, 0.5]**, **Lock Center Tile off** (documented default off), **Rotate 0 degrees** (-360..360), **Smearing 0%** (0..100). Radius is normalized instead of AE pixels so the look scales with layer resolution.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| render | enum | "Tile" | Tile, Fold Aligned, Fold Seamlessly | Render method used for the honeycomb: Tile = each hexagon shows its own portion of the source; Fold Aligned = six-fold mirrored folds at tile scale; Fold Seamlessly = mirrored folds scaled so each hexagon covers a full folded copy of the source. |
| radius | float | 0.25 | 0.02..1 | Hexagon circumradius normalized to min(Width, Height); larger values make bigger tiles that contain a greater portion of the source layer. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized origin of the honeycomb pattern (0..1 across the layer); ignored for the origin when Lock Center Tile is on. |
| lock_center_tile | bool | false | bool | When on, keeps the honeycomb pattern centered on the layer center and ignores Center. Off by default (documented default). |
| rotate | float | 0 | -360..360 (degrees) | Rotates the honeycomb pattern around its center point (Center or layer center when locked). |
| smearing | float | 0 | 0..100 (percent) | Pulls the source toward the center of the effect so each tile samples a different portion of the source layer; 0 = every tile samples the same central portion. |

## Inputs

None (uses `source` only).

## Presets

- **tile_small**: Small hexagons (radius 0.12) in Tile mode.
- **tile_default**: Default honeycomb (radius 0.25, Tile).
- **tile_large**: Large hexagons (radius 0.45, Tile).
- **rotated**: Honeycomb rotated 30 degrees around the layer center.
- **smeared**: Radius 0.2 with 60% Smearing so each tile shows a different part of the source.
- **fold_aligned**: Fold Aligned render: six-fold mirrored folds at tile scale.
- **fold_seamless**: Fold Seamlessly render: each hexagon shows a full mirrored fold of the source.
- **off_center**: Honeycomb origin moved to [0.3, 0.35] (Lock Center Tile off).
- **locked_center**: Lock Center Tile on: Center is ignored and the pattern stays locked to the layer center.

## Limits and edge cases

- The Cycore mapping and fold algorithms are undocumented; the axial hex grid, fold-wedge formulas and Smearing offsets are NinoCut's closed-form reconstruction.
- **Lock Center Tile** on forces the origin to the layer center and ignores Center (documented behavior); off uses Center as origin.
- Fixed output frame; pattern extends beyond the frame implicitly. Bilinear sampling only (no mip-mapping), so very small Radius values alias in the usual way.
- Cost per pixel: one hexagonal cell lookup with one bilinear source sample (plus one atan2/cos/sin pair in fold modes); no loops, no passes.
