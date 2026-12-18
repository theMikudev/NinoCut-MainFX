# VR Sharpen

NinoCut MainFX effect `com.themikudev.mainfx.vr_sharpen`, ported from After Effects 27.0.1 Immersive Video -> VR Sharpen (catalog `fx-native-vr-sharpen`). Output is `rgba8`, same dimensions, premultiplied RGBA.

VR Sharpen sharpens VR footage with a spherically aware unsharp mask. Sharpen Amount sets the relative sharpening from 0 to 100. The low-pass reference is a 5-tap cross (center plus the four spherical neighbors one eye pixel east, west, north and south) evaluated on the sphere tangent basis, so the high-pass detail is taken at matching pixel scale on the sphere rather than from a flat rectangular filter.

## Spherical frame mapping and sampling helper

- **Frame Layout:** **Monoscopic** = one eye fills the whole frame (eye region x0=0, y0=0, ew=W, eh=H). **Stereoscopic Over/Under** = two eyes stacked vertically: top half (y < H/2) is the left eye, bottom half (y >= H/2) is the right eye (ew=W, eh=H/2, y0=0 or H/2). **Stereoscopic Side-by-Side** = two eyes side by side: left half (x < W/2) is the left eye, right half (x >= W/2) is the right eye (ew=W/2, eh=H, x0=0 or W/2). Every eye region is processed independently through the same eye-local mapping; stereo eyes never sample each other.
- **Eye-local equirectangular coordinates:** for pixel (x, y), eu = (x - eye_x0 + 0.5) / eye_w and ev = (y - eye_y0 + 0.5) / eye_h (pixel centers).
- **Spherical coordinates:** hfov = radians(clamp(horizontal_fov, 1, 360)), vfov = radians(clamp(vertical_fov, 1, 180)); longitude lon = (eu - 0.5) * hfov, latitude lat = (0.5 - ev) * vfov.
- **Sphere direction and tangent basis:** d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon)); east e = (cos(lon), 0, -sin(lon)); north n = (-sin(lat) sin(lon), cos(lat), -sin(lat) cos(lon)). A tangent offset (te, tn) in radians (east, north) maps to w = d + te*e + tn*n; the tapped sphere point is lat2 = asin(w.y / |w|), lon2 = atan2(w.x, w.z).
- **Back to eye pixels:** u = mod(lon2 / hfov + 0.5, 1) (longitude wrap repeat), v = clamp(0.5 - lat2 / vfov, 0, 1) (latitude clamp), qx = eye_x0 + u * eye_w - 0.5, qy = eye_y0 + clamp(v * eye_h - 0.5, 0, eye_h - 1).
- **Sampling helper:** bilinear filter (filter = 1) at (qx, qy). Longitude uses wrap repeat: in Monoscopic layout the sampler is called with wrap = 1, so the 360-degree frame seam is bilinearly wrapped; in stereoscopic layouts the eye-local longitude already wraps modulo 1, and the half-pixel margin that would straddle the eye seam is clamped to the active eye border (no cross-eye bleeding). Latitude is clamped to the eye row range (wrap = 0), never wrapping or bleeding into the other eye. East-tangent offsets shift longitude by te / cos(lat), so taps automatically contract toward the poles as equirectangular distortion requires. The center tap (0, 0) reproduces the current pixel.

## Effect formula and caps

- **Amount:** amount = clamp(sharpen_amount, 0, 100) / 100; unsharp gain k = 2 * amount (so 100 -> k = 2.0). Sharpen Amount 0 (k < 0.00002) is an exact identity.
- **One-pixel spherical neighbors:** du = hfov / eye_w, dv = vfov / eye_h (radians per eye pixel). East/west tangent offsets are +-cos(lat) * du (equivalent to +-1 pixel in eye longitude), north/south offsets are +-dv (equivalent to +-1 pixel in eye latitude). All four neighbors are sampled with the bilinear spherical helper.
- **5-tap cross low-pass:** L = (4*C + E + W + N + S) / 8, a [1 4 1] cross approximation of a Gaussian low-pass with the center pixel C taken directly from the current pixel.
- **Unsharp mask:** out = C + k * (C - L) = C + k * (4*C - E - W - N - S) / 8, applied independently to premultiplied R, G and B. Alpha is preserved unchanged, and sharpened RGB is clamped to [0, alpha] to stay premultiplied-valid (overshoot is clamped, never allowed to exceed alpha).
- **Cost / fuel:** one shader, no passes or buffers, 4 bilinear neighbor samples + the center pixel = 5 taps per channel per pixel; constant cost, far inside the 200M fuel budget.
- **Approximations:** After Effects does not document its sharpening kernel, radius, defaults or ranges. NinoCut uses the 5-tap spherical cross unsharp mask above, fixed at one-eye-pixel neighbor spacing, with Sharpen Amount range 0..100 (default 50) and gain 2x at 100%.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| sharpen_amount | float | 50 | 0..100 (%) | Relative sharpening amount 0..100 (default 50). 0 is an exact identity; the unsharp gain is 2 * amount / 100 (0..2). |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | VR frame layout: Monoscopic (one eye fills the whole frame), Stereoscopic Over/Under (left eye = top half, right eye = bottom half) or Stereoscopic Side-by-Side (left eye = left half, right eye = right half). Each eye is mapped independently through its own equirectangular region. |
| horizontal_fov | float | 360 | 1..360 (deg) | Horizontal field of view of each eye in degrees (1..360, default 360). For VR 180 content set 180. |
| vertical_fov | float | 180 | 1..180 (deg) | Vertical field of view of each eye in degrees (1..180, default 180). For VR 180 content set 180. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| subtle | Light spherical sharpening. | sharpen_amount=20 |
| standard | Default detail enhancement. | sharpen_amount=50 |
| crisp | Maximum sharpening amount. | sharpen_amount=100 |
| vr180_detail | VR 180 footage (180x180 FOV), extra detail. | sharpen_amount=60, horizontal_fov=180, vertical_fov=180 |
| stereo_ou | Stereoscopic over/under sharpening. | sharpen_amount=50, frame_layout="Stereoscopic Over/Under" |
| stereo_sbs | Stereoscopic side-by-side sharpening. | sharpen_amount=50, frame_layout="Stereoscopic Side-by-Side" |

## Notes

- Frame Layout default Monoscopic; FOV defaults 360 x 180; for VR 180 content set both FOV fields to 180.
- Because the neighbor spacing is one eye pixel, the effect adapts automatically to frame resolution and to the half-width/half-height eye regions of stereo layouts.
- Sharpen Amount, Horizontal Field of View and Vertical Field of View are animatable.
