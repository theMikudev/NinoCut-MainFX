# VR Converter (native After Effects effect)

NinoCut MainFX effect `com.themikudev.mainfx.vr_converter`, catalog `fx-native-vr-converter`, clean-room remake of the After Effects 27.0.1 Immersive Video **VR Converter**. Output is premultiplied `rgba8` at **custom output dimensions and bounds** (`"output": {"formats": ["rgba8"], "dimensions": "custom"}`).

Source research: After Effects 27.0.1 VR Converter entry (Immersive Video). Adobe documents the input/output format lists and the Re-orient Camera View controls Tilt (X-Axis), Pan (Y Axis), Roll (Z Axis) as keyframeable, but not the internal projection math, defaults, ranges or the cube-map face layouts. Everything below marked "NinoCut definition" is clean-room math chosen for this plugin; no Adobe source code was used.

## Function

VR Converter converts footage between VR layouts: 2D source, equirectangular, cube-map and spherical inputs into the documented VR output layouts, and re-orients the camera view (tilt, pan, roll) without re-stitching. Adobe also mentions logos, supers and image patches, but publishes no controls for them; they are not part of this plugin.

## Documented formats

**Input formats (9, enum `input_format`):** Fisheye (FullDome); Cube-map Facebook 3:2; Cube-map Pano2VR 3:2; Cube-map GearVR 6:1; Equirectangular 16:9; 2D Source; Cube-map 4:3; Sphere-map; Equirectangular 2:1. Default: **Equirectangular 2:1**.

**Output formats (6, enum `output_format`):** Cube-map Pano2VR 3:2; Cube-map GearVR 6:1; Fisheye (FullDome); Equirectangular 16:9; Cube-map Facebook 3:2; Equirectangular 2:1. Default: **Equirectangular 2:1**.

**Re-orient Camera View:** Tilt (X-Axis), Pan (Y Axis), Roll (Z Axis); floats in degrees, default 0, range -180..180 each, all keyframeable (`animatable: true`).

## Spherical model (NinoCut definition)

Shared with the NinoCut VR batch: Y up, +Z forward, +X right. A unit direction is `d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon))`; the front view center is +Z, +X is to the right (lon +90 deg), +Y is up (lat +90 deg).

### Output pixel -> output direction

For output pixel (x, y) on the custom output frame (outW = out_width, outH = out_height):
`ou = (x + 0.5) / outW`, `ov = (y + 0.5) / outH`.

- **Equirectangular 2:1 / Equirectangular 16:9:** full 360 x 180 deg sphere over the whole output frame: `lon = (ou - 0.5) * 2*pi`, `lat = (0.5 - ov) * pi`, `d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon))`. A 16:9 output is the same full-sphere mapping stored in a 16:9 frame (horizontally compressed relative to 2:1).
- **Cube-map atlas (in general):** each atlas cell is a cube face drawn with the standard gnomonic face mapping. Canonical face basis `(F forward, R right, U up)`:
  - right +X: F=(1,0,0), R=(0,0,-1), U=(0,1,0)
  - left -X: F=(-1,0,0), R=(0,0,1), U=(0,1,0)
  - up +Y: F=(0,1,0), R=(1,0,0), U=(0,0,-1)
  - down -Y: F=(0,-1,0), R=(1,0,0), U=(0,0,1)
  - front +Z: F=(0,0,1), R=(1,0,0), U=(0,1,0)
  - back -Z: F=(0,0,-1), R=(-1,0,0), U=(0,1,0)

  For face-local `fu, fv` in 0..1 (fv = 0 at the top of the cell): `a = 2*fu - 1`, `b = 1 - 2*fv`, unnormalized `n = F + a*R + b*U`, `d = n / |n|`.
- **Cube-map GearVR 6:1:** 1 row x 6 columns, order `[right, left, up, down, front, back]`.
- **Cube-map Facebook 3:2:** 3 columns x 2 rows, row-major `top: [right, left, up]`, `bottom: [down, front, back]`.
- **Cube-map Pano2VR 3:2:** 3 columns x 2 rows, row-major `top: [left, up, right]`, `bottom: [down, front, back]` (NinoCut clean-room packing distinct from the Facebook order; Adobe does not publish the Pano2VR face order).
- **Fisheye (FullDome):** square frame, 180-degree forward-hemisphere azimuthal-equidistant fisheye inscribed in the square. `px = 2*ou - 1`, `py = 1 - 2*ov`, `r = sqrt(px^2 + py^2)`. If `r > 1` the pixel is outside the dome and outputs transparent (0,0,0,0). Else `theta = r * pi/2`, `sin(theta) = sin(theta)`, `d = (sin(theta)*px/r, sin(theta)*py/r, cos(theta))` (for r < 1e-6, d = (0,0,1)). Only the forward hemisphere (`d.z >= 0`) is covered.

### Camera re-orientation (NinoCut definition)

Content rotation `R = Ry(pan) * Rx(tilt) * Rz(roll)` (right-handed, Y up, +Z forward; pan/tilt/roll in radians from `Tilt (X-Axis)`, `Pan (Y Axis)`, `Roll (Z Axis)` clamped to -360..360 deg). The sampling ray into the source sphere is `ray = R^T * d_out = Rz(-roll) * Rx(-tilt) * Ry(-pan) * d_out`:

1. `Ry(-pan): (x cos pan - z sin pan, y, x sin pan + z cos pan)`
2. `Rx(-tilt): (x, y cos tilt + z sin tilt, -y sin tilt + z cos tilt)`
3. `Rz(-roll): (x cos roll + y sin roll, -x sin roll + y cos roll, z)`

With zero angles the ray equals the output direction. Positive Pan turns the content to the right (view pans left), positive Tilt brings content from above into view (scene tilts downward), positive Roll rotates the view counter-clockwise about the forward axis. Angles wrap via trig, so the effective range is periodic.

### Input layout: ray direction -> source pixel

The rotated unit ray `(rx, ry, rz)` is mapped to normalized source-layout coordinates `(su, sv)` (`su` right, `sv` down). Source pixel coordinates are `sx = su * sourceW - 0.5`, `sy = sv * sourceH - 0.5` and are sampled with the **bilinear** filter at absolute continuous pixel coordinates (pixel centers at integer coordinates). For equirect inputs the longitude axis wraps seamlessly (wrap = repeat on x, y clamped to 0..sourceH-1 so poles never wrap); all other inputs clamp to the source frame.

- **Equirectangular 2:1 and Equirectangular 16:9:** `lon = atan2(rx, rz)`, `lat = asin(clamp(ry, -1, 1))`, `su = mod(lon/(2*pi) + 0.5, 1)`, `sv = clamp(0.5 - lat/pi, 0, 1)`. Longitude repeats across the 360-degree seam. Both formats use the full-sphere mapping over the whole source frame; only the stored frame aspect differs.
- **Cube maps (Facebook 3:2, Pano2VR 3:2, GearVR 6:1, 4:3):** pick the dominant axis of `ray` (largest `|x|`, `|y|`, `|z|`): +X -> right, -X -> left, +Y -> up, -Y -> down, +Z -> front, -Z -> back. On that face with signed major component `m = |ray . F|`: `a = (ray . R)/m`, `b = (ray . U)/m`; face-local `fu = 0.5*(a + 1)`, `fv = 0.5*(1 - b)`. The face cell is then looked up in the atlas layout of the selected input format (GearVR 6:1 strip, Facebook 3:2 grid, Pano2VR 3:2 grid as above, or the **Cube-map 4:3 cross**: 4 columns x 3 rows with up at (1,0); left, front, right, back at row 1 columns 0,1,2,3; down at (1,2)). `su = (col + fu)/cols`, `sv = (row + fv)/rows`.
- **Fisheye (FullDome) input:** valid only for `rz >= 0` (forward hemisphere); rays with `rz < 0` are transparent. With `sinT = sqrt(rx^2 + ry^2)`, `theta = atan2(sinT, rz)`, `r = theta / (pi/2)`: `su = 0.5 + 0.5 * r * rx / sinT`, `sv = 0.5 - 0.5 * r * ry / sinT` (center (0.5,0.5) when `sinT < 1e-6`). This is the exact inverse of the output fisheye mapping.
- **2D Source:** a flat gnomonic image covering a 90 x 90 degree forward view centered on +Z. Valid only for `rz > 1e-4` with `su = 0.5 + 0.5 * rx / rz`, `sv = 0.5 - 0.5 * ry / rz`; rays outside `0..1` in either coordinate are transparent. So the 2D image appears in the center of the front view (e.g. on the +Z cube face, in the middle of the fisheye or the central region of the equirect frame).
- **Sphere-map:** classic mirror-ball environment map filling a disk centered in the frame: `k = 2 * sqrt(rx^2 + ry^2 + (rz + 1)^2)`, `su = 0.5 + rx / k`, `sv = 0.5 - ry / k`. +Z maps to the disk center (0.5,0.5), the equator maps to radius 0.354, and -Z degenerates to the rim (radius 0.5); the corners of the square frame are unused. The exact -Z ray (k <= 1e-6) is transparent. Sphere-map is input-only (not a documented output format).

Finally, the output pixel is the bilinear source sample (premultiplied RGBA; RGB and A sampled identically so transparent pixels never bleed color) clamped to 0..1; invalid/outside regions are written as transparent (0,0,0,0).

## Custom output dimensions and bounds (NinoCut SDK 1.7.0)

Let `h = max(1, round(min(sourceW, sourceH) / 2))` and `k = max(1, round(2*h / 9))`. The DSL `output { format = rgba8; width; height; offset_x; offset_y; }` block computes:

| output_format | Output width | Output height | Aspect | Example source 64x64 (h=32, k=7) |
| --- | --- | --- | --- | --- |
| Equirectangular 2:1 | `4*h` | `2*h` | 2:1 | 128 x 64 |
| Equirectangular 16:9 | `16*k` | `9*k` | 16:9 | 112 x 63 |
| Cube-map Pano2VR 3:2 | `3*h` | `2*h` | 3:2 | 96 x 64 |
| Cube-map Facebook 3:2 | `3*h` | `2*h` | 3:2 | 96 x 64 |
| Cube-map GearVR 6:1 | `6*h` | `h` | 6:1 | 192 x 32 |
| Fisheye (FullDome) | `2*h` | `2*h` | 1:1 | 64 x 64 |

**Bounds origin:** `offset_x = round((sourceW - outW) / 2)`, `offset_y = round((sourceH - outH) / 2)`. The output frame is therefore centered on the source frame in bounds coordinates (e.g. 64x64 source -> 128x64 output: bounds origin (-32, 0); GearVR 192x32: bounds origin (-64, 16)). The descriptor reports `out_width`/`out_height` and `bounds_x = offset_x`, `bounds_y = offset_y`. The shader maps output pixels by their output-frame UV `(x+0.5)/out_width`, `(y+0.5)/out_height` and samples the source in absolute source pixel coordinates, so the output always fills the full custom frame. Rendered PNG/JPEG/WebP files contain the full output frame; bounds origin is not embedded in image/video files and is exposed programmatically as `EffectOutput.bounds`. Example source 64x64 offsets: Equirect 2:1 (-32, 0); Equirect 16:9 (-24, 0); cube 3:2 (-16, 0); GearVR 6:1 (-64, 16); Fisheye (0, 0).

**Limits/caps:** output width/height are finite integer pixel counts, rounded to the nearest positive integer, max dimension 16384 and max 256 MiB output enforced by the host. With the formulas above the host caps bind for very large sources: GearVR 6:1 (6h wide) exceeds the 16384-pixel max dimension once h > 2730 (min(sourceW, sourceH) > 5460), Equirectangular 2:1 (4h) exceeds it once h > 4096, and Equirectangular 2:1 exceeds 256 MiB at h > 2896 (32*h^2 bytes); such calls are rejected by the host as invalid dimensions/output size. Example 4096 x 2048 source (min side 2048, h = 1024, k = 228): Equirect 2:1 = 4096 x 2048, cube 3:2 = 3072 x 2048, GearVR 6:1 = 6144 x 1024, Equirect 16:9 = 3648 x 2052, Fisheye = 2048 x 2048, all well within 16384 and 256 MiB. Fuel is 200M per frame; every valid output pixel performs one bilinear source sample (4 texel reads per channel), so large custom frames eventually hit the per-frame fuel budget (closed-form, single shader, no passes/buffers/state).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input_format | enum | "Equirectangular 2:1" | 9 documented formats: Fisheye (FullDome), Cube-map Facebook 3:2, Cube-map Pano2VR 3:2, Cube-map GearVR 6:1, Equirectangular 16:9, 2D Source, Cube-map 4:3, Sphere-map, Equirectangular 2:1 | Source layout of the footage. |
| output_format | enum | "Equirectangular 2:1" | 6 documented formats: Cube-map Pano2VR 3:2, Cube-map GearVR 6:1, Fisheye (FullDome), Equirectangular 16:9, Cube-map Facebook 3:2, Equirectangular 2:1 | Target layout; selects the custom output frame size and bounds offset. |
| tilt_x | float | 0 | -180..180 deg | Camera tilt around X (Re-orient Camera View); positive brings content from above into view. Keyframeable. |
| pan_y | float | 0 | -180..180 deg | Camera pan around Y; positive turns the content right (view pans left). Keyframeable. |
| roll_z | float | 0 | -180..180 deg | Camera roll around Z (forward axis); tilts the horizon. Keyframeable. |

## Presets

| Preset | Input -> Output | Output size (64x64 source) | Orientation / notes |
| --- | --- | --- | --- |
| equirect_2to1 | Equirectangular 2:1 -> Equirectangular 2:1 | 128 x 64 | Identity orientation; default resize/bounds (-32, 0). |
| equirect_2to1_to_16x9 | Equirectangular 2:1 -> Equirectangular 16:9 | 112 x 63 | Aspect change to 16k x 9k. |
| equirect_16x9_to_cube_facebook | Equirectangular 16:9 -> Cube-map Facebook 3:2 | 96 x 64 | pan 30, tilt -10. |
| cube_facebook_3x2 | Equirectangular 2:1 -> Cube-map Facebook 3:2 | 96 x 64 | Bounds (-16, 0). |
| cube_pano2vr_3x2_tilt | Equirectangular 2:1 -> Cube-map Pano2VR 3:2 | 96 x 64 | tilt 20, pan -30. |
| facebook_to_pano2vr | Cube-map Facebook 3:2 -> Cube-map Pano2VR 3:2 | 96 x 64 | roll 12; re-packs the 3:2 grids. |
| gearvr_strip_6x1 | Equirectangular 2:1 -> Cube-map GearVR 6:1 | 192 x 32 | roll -15; bounds (-64, 16). |
| pano2vr_to_gearvr | Cube-map Pano2VR 3:2 -> Cube-map GearVR 6:1 | 192 x 32 | pan -20, tilt 10. |
| fisheye_fulldome_tilt | Equirectangular 2:1 -> Fisheye (FullDome) | 64 x 64 | tilt 15, pan 20; circular dome, outside disk transparent. |
| fisheye_to_equirect_roll | Fisheye (FullDome) -> Equirectangular 16:9 | 112 x 63 | roll 25; back hemisphere of the source is transparent. |
| cube43_to_equirect | Cube-map 4:3 -> Equirectangular 2:1 | 128 x 64 | tilt -15, pan 40; unwraps the 4x3 cross. |
| sphere_map_to_fisheye | Sphere-map -> Fisheye (FullDome) | 64 x 64 | roll 10. |
| two_d_source_to_equirect | 2D Source -> Equirectangular 16:9 | 112 x 63 | pan 16, tilt 8; 2D card projected into the front view. |

All 9 input formats and all 6 output formats are covered by the presets.

## Notes, approximations and caps

- **Clean-room approximations:** Adobe does not document VR Converter's projection math, face orders, defaults, ranges, FOVs or the logo/super/patch controls. NinoCut defines the spherical model, face bases, cube atlas orders (GearVR 6:1 [right, left, up, down, front, back]; Facebook 3:2 [right, left, up / down, front, back]; Pano2VR 3:2 [left, up, right / down, front, back]; 4:3 cross as above), 180-degree equidistant FullDome fisheye, 90 x 90 degree gnomonic 2D Source and mirror-ball Sphere-map; defaults are 2:1 equirect in and out with zero orientation.
- **When input and output layouts match at zero rotation**, the sphere mapping round-trips (equirect -> equirect and cube -> same cube atlas are exact modulo bilinear resampling); converting between layouts at zero rotation preserves content direction.
- **Transparency:** outside the fisheye disk, in the back hemisphere of a FullDome input, outside the 2D Source 90-degree rectangle, or at the exact Sphere-map singularity, output is transparent (0,0,0,0), which composites cleanly over other layers.
- **Cost:** one shader, no passes, no buffers, no persistent state, no extra inputs; at most one bilinear source sample (4 texels) per channel per valid pixel. Fuel limit is 200M/frame in the host.
- **Bit depth / color:** Adobe lists 8/16/32 bpc and GPU (OpenCL) support; NinoCut computes in f32 and outputs premultiplied RGBA8, same as the rest of the MainFX suite.
- **Media:** custom output frames are fully supported for single-frame PNG/JPEG/WebP renders; multi-frame renders require identical final dimensions (they are constant for fixed params since output_format is non-animatable) and `--split` applies the effect in the parent after merging raw frames.
