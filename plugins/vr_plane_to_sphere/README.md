# VR Plane to Sphere

NinoCut MainFX effect `com.themikudev.mainfx.vr_plane_to_sphere` — After Effects 27.0.1 Immersive Video **VR Plane to Sphere** (places a 2D element plane into a VR spherical view).

## Function

In After Effects, VR Plane to Sphere adds text, logos, graphics and other 2D elements to Monoscopic or Stereoscopic VR footage by placing the 2D element into the VR view. Controls: Frame Layout, Scale (Degrees), Stereo Disparity (Degrees) for 3D pop-out, Feather, Rotate Source X/Y/Z, Rotate Projection X/Y/Z and Horizontal/Vertical Field of View (default 360x180; VR 180 uses 180x180).

## How it works in NinoCut (source 2D element → equirect output)

NinoCut effect plugins have exactly one implicit source layer and must return the same frame dimensions, so this plugin implements **VR Plane to Sphere as a card projector**: the **source layer is the 2D element** (premultiplied RGBA, e.g. a logo/title/graphic) and the **output is the VR equirectangular frame** (per Frame Layout eye halves) in which that element appears as a flat plane/card floating at the projection direction. The plugin does **not** warp, rotate or overlay the source as a full-frame background; every output pixel outside the projected card is transparent (0,0,0,0), so composite the result layer over VR footage with normal layer stacking. There is no extra background input in this plugin.

## Spherical model (NinoCut)

These VR plugins mirror the controls of the Adobe After Effects 27.0.1 Immersive Video effects, whose internal GPU math is undocumented; the formulas below are NinoCut definitions and are shared by the whole VR batch:

- **Frame Layout** splits the output frame into eye views. `Monoscopic`: one view spanning the whole frame. `Stereoscopic Over/Under`: left eye = top half, right eye = bottom half. `Stereoscopic Side-by-Side`: left eye = left half, right eye = right half. Every eye is processed independently at half-frame resolution on its own source half; stereo halves never bleed into each other.
- **Eye UV**: for pixel (x, y) inside an eye view of size (eyeW, eyeH) with origin (offX, offY), local pixel (lx, ly) = (x - offX, y - offY) and `u = (lx + 0.5) / eyeW`, `v = (ly + 0.5) / eyeH`.
- **Angles**: `lon = (u - 0.5) * radians(HFOV)`, `lat = (0.5 - v) * radians(VFOV)`. Defaults HFOV = 360 degrees, VFOV = 180 degrees (full equirectangular). For VR 180 content set both to 180.
- **Sphere direction** (Y up, +Z forward, right-handed): `d = (cos(lat) * sin(lon), sin(lat), cos(lat) * cos(lon))`. Center of the eye (u = 0.5, v = 0.5) looks along +Z.
- **Inverse mapping**: `lon2 = atan2(dx, dz)`, `lat2 = asin(clamp(dy, -1, 1))`, `u2 = lon2 / radians(HFOV) + 0.5`, `v2 = 0.5 - lat2 / radians(VFOV)`.
- **Sampling**: source is sampled bilinear (premultiplied RGBA8) at absolute continuous pixel coordinates `(offX + clamp(u2 * eyeW - 0.5, 0, eyeW - 1), offY + clamp(v2 * eyeH - 0.5, 0, eyeH - 1))`. Longitude `u2` repeats/wraps via floor modulo (`mod(u2, 1)`); latitude `v2` clamps to 0..1. With zero rotation and 360x180 FOV the mapping is pixel-exact identity (each output pixel samples the same input pixel).
- **Caps and approximations**: all effects are closed-form, deterministic per pixel/frame, use no extra inputs, no passes and no buffers, output premultiplied `rgba8` at source dimensions, and stay well inside the 200M/frame fuel budget (a handful of trig/noise calls and at most 4 bilinear taps per pixel). Adobe renders these effects on the GPU at 8/16/32 bpc; NinoCut computes in f32 and outputs RGBA8.

### Plane-to-sphere formulas (NinoCut definition)

1. **Eye ray**: from the output eye UV and FOV compute `lon`, `lat` and direction `d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon))`.
2. **Stereo disparity**: in stereo layouts only, the ray longitude is shifted by `yaw = -d/2` (left eye) or `+d/2` (right eye) where `d = radians(Stereo Disparity Degrees)`. This produces crossed disparity for positive values: the element appears shifted right in the left eye and left in the right eye, i.e. popped out toward the viewer. Negative values give uncrossed disparity (pushed into the sphere). Monoscopic layout ignores disparity.
3. **Projection rotation**: the card's placement in the sphere is content rotation `R_proj = Ry(rp_y) * Rx(rp_x) * Rz(rp_z)`; the ray in projection space is `p = R_proj^T * d` (sequential inverse rotations about Y, X, Z, right-handed with Y up / +Z forward; positive Y moves the card right, positive X moves it down, positive Z orbits/rolls it).
4. **Source rotation**: the card's orientation about its own anchor (card center `C = (0, 0, 1)` in projection space) is `R_src = Ry(rs_y) * Rx(rs_x) * Rz(rs_z)`. With `ca = cos(rs_y)`, `sa = sin(rs_y)`, `cb = cos(rs_x)`, `sb = sin(rs_x)`, `cc = cos(rs_z)`, `sc = sin(rs_z)`, the columns of `R_src` are `X = (cc*ca + sc*sb*sa, sc*cb, -cc*sa + sc*sb*ca)`, `Y = (-sc*ca + cc*sb*sa, cc*cb, sc*sa + cc*sb*ca)`, `Z = (cb*sa, -sb, cb*ca)`. X/Y tilt the card about its center in 3D (perspective foreshortening, center stays at the projection location), Z rolls it in its own plane.
5. **Card intersection**: the card plane passes through `C` with normal `Z`; the ray `p` from the sphere center hits it at `t = Z.z / (Z . p)` (valid if `|Z . p| > 1e-6` and `t > 1e-4`). Let `Q = t * p - C`; planar card coordinates are `a = Q . X`, `b = Q . Y`. The rectangle has half-width `hw = tan(radians(Scale Degrees) / 2)` (Scale is the horizontal angular width of the card as seen from the sphere center) and half-height `hh = hw * height / width` (source aspect ratio preserved). Element UV is `u = 0.5 + a / (2 hw)`, `v = 0.5 - b / (2 hh)`. The pixel hits the element only if `t > 1e-4` and both UVs are in 0..1; otherwise output is transparent. The plane is a single geometric surface hit from either side: rotating X or Y past 90 degrees shows the mirrored back of the element (double-sided), and edge-on orientations (`Z.z ~ 0`) vanish.
6. **Feather**: edge distance `e = min(u, 1-u, v, 1-v)`; with `f = Feather/100 * 0.5`, the mask is `smoothstep(0, f, e)` (or 1 when `f <= 1e-4`). At 100% feather the alpha fades from full at the card center to zero at every edge. The source is sampled bilinearly at `(clamp(u * width - 0.5, 0, width-1), clamp(v * height - 0.5, 0, height-1))` and multiplied by the mask (RGB and alpha, keeping premultiplication).
7. **Identity/limits**: with all rotations 0, looking at the sphere center (u = 0.5, v = 0.5), the ray hits the card center and samples the source center pixel; every other pixel is transparent. Rotation angles are wrapped by trig (effective range +-180 degrees).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | Frame layout of the VR footage: Monoscopic (one view), Stereoscopic Over/Under (left eye top half, right eye bottom half) or Stereoscopic Side-by-Side (left eye left half, right eye right half). Each eye is processed independently. |
| scale_degrees | float | 60 | 1..179 (degrees) | Angular width of the 2D element plane as seen from the sphere center (horizontal angular extent at the card center, 1..179 degrees). Height follows the source layer aspect ratio. |
| stereo_disparity_degrees | float | 0 | -30..30 (degrees) | Horizontal angular separation between the left and right eye views; positive values give crossed disparity so the element pops out toward the viewer (left eye sees it at +d/2, right eye at -d/2). Ignored in Monoscopic layout. Keyframeable for animated 3D pop. |
| feather | float | 10 | 0..100 (percent) | Softness of the element edges as a percentage of half the normalized card size (100 fades from the center to every edge). |
| rotate_source_x | float | 0 | -180..180 (degrees) | Tilts the 2D element card around its horizontal X axis through the anchor (3D foreshortening). Keyframeable. |
| rotate_source_y | float | 0 | -180..180 (degrees) | Turns the 2D element card around its vertical Y axis through the anchor (3D foreshortening). Keyframeable. |
| rotate_source_z | float | 0 | -180..180 (degrees) | Rolls the 2D element card in its own plane around the anchor. Keyframeable. |
| rotate_projection_x | float | 0 | -180..180 (degrees) | Rotates the element position in the spherical environment around the X axis (positive moves the element downward from the equator). |
| rotate_projection_y | float | 0 | -180..180 (degrees) | Rotates the element position in the spherical environment around the Y axis (positive moves the element to the right of center). |
| rotate_projection_z | float | 0 | -180..180 (degrees) | Rotates the element position in the spherical environment around the Z (forward) axis, orbiting around the view center. |
| horizontal_fov | float | 360 | 30..360 (degrees) | Horizontal angular extent of the equirectangular frame. 360 = full sphere; set to 180 (with Vertical Field of View 180) for VR 180 footage. |
| vertical_fov | float | 180 | 30..180 (degrees) | Vertical angular extent of the equirectangular frame. 180 = pole to pole; set to 180 for VR 180 footage. |

## Presets

- `centered_card` — Square element floating at the center of the VR view with 60-degree width and soft edges.
- `tilted_logo` — Card turned 25 degrees around Y and tilted -10 degrees around X for a 3D perspective look.
- `left_banner` — Wide banner placed 35 degrees to the left and 5 degrees down.
- `right_poster_rolled` — Poster placed 40 degrees right, rolled around the view axis and slightly rotated in-plane.
- `stereo_popout_sbs` — Side-by-Side stereo card with 6 degrees of crossed disparity for strong pop-out.
- `stereo_popout_ou` — Over/Under stereo card with 4 degrees of crossed disparity and softer edges.
- `vr180_stereo_ou` — VR 180 (FOV 180x180) Over/Under stereo element offset 15 degrees right with mild disparity.
- `bottom_caption` — Wide caption strip lowered 18 degrees below the equator with heavy edge feathering.

## Notes, caps and approximations

- **Resolution note**: NinoCut effects cannot change frame dimensions, so the equirect output frame has the same pixel dimensions as the 2D element layer. For a full-resolution VR output, use an element layer (or NinoCut composition/frame) at the target VR frame size; the card's angular size is controlled by Scale (Degrees) and its position by Rotate Projection.
- **Compositing note**: the output contains only the projected element (transparent elsewhere); this plugin does not warp/rotate an existing 360 background. Layer the result over the VR footage in the project timeline.
- **Double-sided card**: the card plane is intersected for t > 0 from either face, so tilting X/Y beyond 90 degrees shows the mirrored back of the element (center stays anchored at the projection location); edge-on orientations where the plane contains the sphere center (Z.z ~ 0) produce transparent pixels.
- **Stereo**: left/right eyes evaluate the same card with opposite longitude shifts of Stereo Disparity / 2. Disparity is capped to +-45 degrees in the shader and +-30 degrees in the manifest; ignored in Monoscopic layout.
- Adobe documents the controls and keyframeability (Stereo Disparity, Rotate Source) but not the internal projection math; the gnomonic perspective card above is a NinoCut definition. Cost per pixel: one ray rotation chain and at most 4 bilinear taps (only inside the card).
- Output is premultiplied RGBA8 at source dimensions; FOV controls the angular extent of the output equirect frame (180x180 for VR180).
