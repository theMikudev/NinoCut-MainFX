# CC Kaleida

NinoCut MainFX effect `com.themikudev.mainfx.cc_kaleida` (After Effects 27.0.1 Stylize, Cycore CC Kaleida, catalog `fx-native-cc-kaleida`).

CC Kaleida creates a kaleidoscope: a source tile is mirrored and repeated around a center point. **Size** sets tile size, **Mirroring** selects one of the nine documented styles, **Rotation** rotates the mirrored tile area, **Center** with **Floating Center** moves the kaleidoscope origin. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut definition)

Let `W, H` be the frame size, `R = clamp(Size, 0.05, 1.5) * min(W, H)` the tile radius, and `C` the effective center: `(0.5*W, 0.5*H)` when Floating Center is off (documented default), otherwise `(Center.x * W, Center.y * H)`. Let `theta = radians(Rotation)`.

1. Pixel offset from center, inverse-rotated into pattern space: `vx = dx*cos(theta) + dy*sin(theta)`, `vy = -dx*sin(theta) + dy*cos(theta)` with `(dx, dy) = (x - Cx, y - Cy)`.
2. Fold `v` into a source offset `u` by the selected Mirroring style, using the triangle mirror wave `tri(v, T) = T/2 - |mod(v, 2T) - T|` (range `[-T/2, T/2]`, period `2T`, mirrored at every multiple of `T`), radial mirror `rm = mod(rho, 2R); rf = rm < R ? rm : 2R - rm`, and polar angle `phi = atan2(vy, vx)`:
   - **Unfold**: 6 rotational fan slices (no mirror): `a = mod(phi, pi/3)`, `u = rf * (cos a, sin a)`.
   - **Wheel**: 6-fold mirrored wheel: `a = mod(phi + pi/6, pi/3) - pi/6`, `u = rf * (cos a, sin a)`.
   - **Fish Head**: half-drop mirrored lattice: `gy = floor(vy / R)`, `ux = 2 * tri(vx + mod(gy, 2) * R/2, R)`, `uy = 2 * tri(vy, R)`.
   - **Can Meas**: 4 rotational pinwheel slices: `a = mod(phi, pi/2)`, `u = rf * (cos a, sin a)`.
   - **Flip Flop**: mirrored columns with alternating vertical drop: `gx = floor(vx / R)`, `ux = 2 * tri(vx, R)`, `uy = 2 * tri(vy + mod(gx, 2) * R, R)`.
   - **Flower**: 8-fold mirrored petals: `a = mod(phi + pi/8, pi/4) - pi/8`, `u = rf * (cos a, sin a)`.
   - **Dia Cross**: 45-degree diamond mirror lattice: `ax = (vx + vy)/sqrt(2)`, `ay = (vx - vy)/sqrt(2)`, `ux = 2 * tri(ax, R)`, `uy = 2 * tri(ay, R)`.
   - **Flipper**: mirrored rows with alternating horizontal flips: `gy = floor(vy / R)`, `ux = 2 * tri(vx + mod(gy, 2) * 2R, 2R)`, `uy = 2 * tri(vy, R)`.
   - **Starlish**: 5-fold mirrored wheel (72-degree copies) with radial star ripple: `a = mod(phi + pi/5, 2pi/5) - pi/5`, `rf' = rf * (1 + 0.22 * cos(5a))`, `u = rf' * (cos a, sin a)`.
3. Rotate the folded offset back to layer space: `q = (ux*cos(theta) - uy*sin(theta), ux*sin(theta) + uy*cos(theta))`, and sample the source bilinearly at `C + q` clamped to the layer edges.

Higher Size values enlarge the tiles so each tile covers a greater portion of the source layer. At Rotation 0 and large Size, every tile is a reflected (or rotated, for Unfold/Can Meas) copy of the source region around C.

## Defaults and NinoCut choices

Adobe does not document numeric defaults. NinoCut defaults: **Center [0.5, 0.5]**, **Size 0.35** (normalized to min(W, H); range 0.05..1.5), **Mirroring Wheel**, **Rotation 0 degrees** (-360..360), **Floating Center off** (documented default off). Size is normalized rather than in AE pixels so the pattern scales with layer resolution.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized point of origin of the kaleidoscope tiling; only used when Floating Center is on. |
| size | float | 0.35 | 0.05..1.5 | Tile size normalized to min(Width, Height); higher values make bigger tiles that contain a greater portion of the source layer. |
| mirroring | enum | "Wheel" | Unfold, Wheel, Fish Head, Can Meas, Flip Flop, Flower, Dia Cross, Flipper, Starlish | Kaleidoscope mirroring style (the nine documented Cycore styles, each implemented as a distinct sector-folding / mirror-tiling transform). |
| rotation | float | 0 | -360..360 (degrees) | Rotates the source tile area that is mirrored around the center; the tile pattern itself rotates with it. |
| floating_center | bool | false | bool | When on, centers the kaleidoscope on the Center control position; when off (documented default), the effect is always centered on the layer regardless of Center. |

## Inputs

None (uses `source` only).

## Presets

- **unfold**: Unfold style: 6 rotational fan slices with radial mirror folding.
- **wheel**: Wheel style: classic 6-fold mirrored kaleidoscope wheel.
- **fish_head**: Fish Head style: half-drop mirrored brick lattice.
- **can_meas**: Can Meas style: 4 rotational pinwheel slices with radial mirror folding.
- **flip_flop**: Flip Flop style: mirrored columns with alternating vertical half-drop.
- **flower**: Flower style: 8-fold mirrored petals.
- **dia_cross**: Dia Cross style: 45-degree diamond mirror lattice.
- **flipper**: Flipper style: mirrored rows with alternating horizontal flips.
- **starlish**: Starlish style: 5-fold mirrored wheel with radial star ripple.
- **floating_wheel**: Wheel with Floating Center on, centered at [0.35, 0.4].
- **rotated_flower**: Flower style rotated by 20 degrees with slightly smaller tiles (size 0.3).

## Limits and edge cases

- All nine documented Mirroring styles are implemented with distinct closed-form fold/mirror transforms; because the Cycore algorithms are undocumented, each style is a NinoCut reconstruction (angle-sector folding for the radial styles, `tri` mirror tiling for the lattice styles) rather than a bit-exact match of the named AE patterns.
- **Floating Center** off ignores Center and always centers on the layer (documented behavior); on centers on Center.
- Sampling is bilinear with clamped edges; regions folded beyond the layer border repeat the edge pixels. Cost per pixel: a few trig calls and one bilinear sample, no loops or passes.
- Unlike AE, native motion-blur awareness is not applicable to a still-image NinoCut plugin.
