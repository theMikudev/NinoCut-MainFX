# Basic 3D

NinoCut MainFX effect `com.themikudev.mainfx.basic_3d` (After Effects 27.0.1 Obsolete, catalog `fx-native-basic-3d`).

Basic 3D is Adobe's obsolete legacy layer-in-3D-space effect (retained for old projects; Adobe recommends the 3D layer switch for new work). NinoCut implements it as a single-pass projective remap of the flat layer with **Swivel** (rotation around the vertical axis), **Tilt** (rotation around the horizontal axis), **Distance To Image** (perspective camera distance), an optional **Specular Highlight** glint and the documented **Draw Preview Wireframe** compatibility flag. Output is `rgba8` at source dimensions; premultiplied RGBA is sampled once per pixel with bilinear filtering (the documented Best-quality subpixel path).

## Projection model (explicit NinoCut definition)

Work in layer-centered pixel coordinates `u = source_x - cx`, `v = source_y - cy` with `cx = (W-1)/2`, `cy = (H-1)/2`, X right, Y down, **Z toward the viewer**. Let `S = radians(Swivel)`, `T = radians(Tilt)`, `diag = hypot(W, H)` and camera distance `D = (Distance To Image / 100) * diag` (pixels; clamped to 10..1000% in the manifest, shader clamps 10..1000). The camera sits at `(0, 0, D)` looking at the layer plane `Z = 0`.

1. **Swivel around the vertical axis:** `X1 = u cos S`, `Y1 = v`, `Z1 = u sin S`. Positive Swivel moves the right side (u > 0) toward the viewer (Z > 0) and past 90 degrees exposes the mirrored back side, as documented.
2. **Tilt around the horizontal axis:** `X2 = X1`, `Y2 = Y1 cos T - Z1 sin T`, `Z2 = Y1 sin T + Z1 cos T`. Positive Tilt moves the top edge (Y1 < 0) away from the viewer (Z2 < 0), i.e. tilts the layer backward.
3. **Perspective divide:** `denom = D - Z2`; screen position is `sx = cx + X2 * D / denom`, `sy = cy + Y2 * D / denom`. With Swivel = Tilt = 0 this is exact identity.
4. **Inverse mapping (closed form, no iteration):** the forward map is a planar homography in (u, v). For each output pixel `dx = x - cx`, `dy = y - cy`, NinoCut solves the linear system
   - `(D cos S + dx sin S cos T) u + (dx sin T) v = dx D`
   - `(sin S (D sin T - dy cos T)) u + (D cos T + dy sin T) v = dy D`
   for `(u, v)` via Cramer's rule (determinant threshold `1e-6 * max(D^2, 1)`). Pixels where the determinant vanishes (edge-on view near Swivel +/-90 degrees, +/-270) are transparent.
5. **Sampling.** Source coordinate `(cx + u, cy + v)`; if it lies inside `[0, W-1] x [0, H-1]` (0.0005 px tolerance) the source is sampled **once** with bilinear filtering (premultiplied RGBA, clamped inside the frame after the bounds check); otherwise the pixel is transparent. There is no supersampling and no second sample.

**No diffuse lighting/shadows:** Basic 3D has no scene, no light-dependent shading and no shadow; only the optional specular glint described below modifies RGB.

### Specular Highlight

Adobe documents a single glint from a light source that is always above, behind and to the left of the viewer, so the image must be tilted backward to show it; it is visible only at Best quality. NinoCut evaluates it (at all times, since NinoCut's plugin renderer is always Best-quality/subpixel):

- Light position relative to the layer center is fixed at `Lp = (-0.9 diag, -0.9 diag, -0.6 diag)` (left = -X, above = -Y, behind the layer plane = -Z / farther from the viewer). Viewer is `(0, 0, D)`.
- For each visible pixel, the rotated surface point `P = (X2, Y2, Z2)` is reconstructed from `(u, v)`, the outward surface normal is `N = (-sin S, -cos S sin T, cos S cos T)`, and the Blinn half-vector is `H = normalize(normalize(P - camera) + normalize(P - Lp))`.
- With `spec = clamp(Specular Highlight, 0, 100) / 100`, the additive glint is `glint = spec * max(N dot H, 0)^12 * 1.5`, added equally to straight R, G and B before clamping to 0..1 and re-premultiplying by alpha. At flat/default orientation the half-vector is far from the normal so the glint is negligible; tilting backward (positive Tilt, especially with some Swivel) brings N·H toward 1 and reveals it.

### Preview / Draw Preview Wireframe

Adobe's **Preview** (checkbox **Draw Preview Wireframe**) draws a wireframe outline only at **Draft** quality instead of image content; switching to Best draws image content and deselecting it shows final results. NinoCut effect plugins have no Draft/Best layer-quality switch and always produce the Best-quality subpixel image output, so `preview_wireframe` is provided as an After Effects compatibility control and **does not change rendered pixels**.

## Defaults and NinoCut choices

Adobe does not publish defaults, ranges or units for Basic 3D controls. NinoCut defaults: Swivel 0, Tilt 0, Distance To Image 100 (% of layer diagonal = 1.0 x diagonal), Specular Highlight 0%, Preview off. Ranges: Swivel/Tilt -360..360 degrees, Distance 10..1000, Specular Highlight 0..100%. Expressing distance as percent of the layer diagonal keeps perspective identical at every resolution (a pixel distance would behave differently at 64 px and 4K). The glint exponent (12), gain (1.5) and light position are NinoCut implementation choices; Adobe does not document the glint math.

## Parameters

${paramsTable(params)}

## Limits and edge cases

- Single pass, exactly one bilinear source lookup (4 channel reads) per pixel plus a small closed-form specular calculation when Specular Highlight > 0; no loops, well within the 200M fuel budget.
- Singular determinants (edge-on views around Swivel = 90/270 degrees with Tilt = 0) and geometry projected outside the source bounds become transparent. Views beyond 90 degrees show the mirrored back side as documented.
- Tilt/forward rotation is not clipped against the camera plane explicitly; the homography stays bounded by the source-bounds check and clamps only inside valid source coordinates.
- Perspective strength depends on Distance To Image relative to the diagonal: at 100 the nearest rotated corner can be magnified up to roughly 2x at 90-degree rotations; smaller distances increase stretch and the chance of transparent out-of-frame pixels, while large values approach orthographic projection.
- Preview wireframe is a documented no-op in NinoCut (always Best quality); no Draft-quality wireframe is rendered.

## Presets

${presets.map(p => '- **' + p.name + '**: ' + p.description).join('\n')}

## Build

`Build.exe --dir plugins\basic_3d --check --json` then `Build.exe --dir plugins\basic_3d --json`.
License MIT. Original NinoCut DSL v3 implementation.
