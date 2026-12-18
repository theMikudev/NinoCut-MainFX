# VR Blur

NinoCut MainFX effect `com.themikudev.mainfx.vr_blur`, ported from After Effects 27.0.1 Immersive Video -> VR Blur (catalog `fx-native-vr-blur`). Output is `rgba8`, same dimensions, premultiplied RGBA.

VR Blur blurs VR footage with a spherically aware kernel so that the blur follows the geometry of the equirectangular sphere instead of sliding over the flat frame. Blurriness sets an angular Gaussian radius; the kernel is evaluated along the local tangent basis at every pixel, which automatically shrinks horizontal pixel offsets toward the poles and wraps cleanly in longitude across the 360-degree seam. Each stereoscopic eye is blurred only inside its own frame region.

## Spherical frame mapping and sampling helper

- **Frame Layout:** **Monoscopic** = one eye fills the whole frame (eye region x0=0, y0=0, ew=W, eh=H). **Stereoscopic Over/Under** = two eyes stacked vertically: top half (y < H/2) is the left eye, bottom half (y >= H/2) is the right eye (ew=W, eh=H/2, y0=0 or H/2). **Stereoscopic Side-by-Side** = two eyes side by side: left half (x < W/2) is the left eye, right half (x >= W/2) is the right eye (ew=W/2, eh=H, x0=0 or W/2). Every eye region is processed independently through the same eye-local mapping; stereo eyes never sample each other.
- **Eye-local equirectangular coordinates:** for pixel (x, y), eu = (x - eye_x0 + 0.5) / eye_w and ev = (y - eye_y0 + 0.5) / eye_h (pixel centers).
- **Spherical coordinates:** hfov = radians(clamp(horizontal_fov, 1, 360)), vfov = radians(clamp(vertical_fov, 1, 180)); longitude lon = (eu - 0.5) * hfov, latitude lat = (0.5 - ev) * vfov.
- **Sphere direction and tangent basis:** d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon)); east e = (cos(lon), 0, -sin(lon)); north n = (-sin(lat) sin(lon), cos(lat), -sin(lat) cos(lon)). A tangent offset (te, tn) in radians (east, north) maps to w = d + te*e + tn*n; the tapped sphere point is lat2 = asin(w.y / |w|), lon2 = atan2(w.x, w.z).
- **Back to eye pixels:** u = mod(lon2 / hfov + 0.5, 1) (longitude wrap repeat), v = clamp(0.5 - lat2 / vfov, 0, 1) (latitude clamp), qx = eye_x0 + u * eye_w - 0.5, qy = eye_y0 + clamp(v * eye_h - 0.5, 0, eye_h - 1).
- **Sampling helper:** bilinear filter (filter = 1) at (qx, qy). Longitude uses wrap repeat: in Monoscopic layout the sampler is called with wrap = 1, so the 360-degree frame seam is bilinearly wrapped; in stereoscopic layouts the eye-local longitude already wraps modulo 1, and the half-pixel margin that would straddle the eye seam is clamped to the active eye border (no cross-eye bleeding). Latitude is clamped to the eye row range (wrap = 0), never wrapping or bleeding into the other eye. East-tangent offsets shift longitude by te / cos(lat), so taps automatically contract toward the poles as equirectangular distortion requires. The center tap (0, 0) reproduces the current pixel.

## Effect formula and caps

- **Blurriness -> angular sigma:** sigma = radians(clamp(blurriness, 0, 60)); default 10 degrees. Adobe documents Blurriness only as the "convolution kernel radius" and publishes no default or range; NinoCut defines it as the angular Gaussian sigma on the sphere and caps it at 60 degrees for the sampling budget.
- **Identity:** sigma < 0.001 (Blurriness 0) copies the current source pixel exactly.
- **13-tap tangent Gaussian:** a 3x3 grid with tangent offsets (i*sigma, j*sigma), i,j in {-1, 0, 1}, weight exp(-0.5*(i^2 + j^2)) (center 1, axial 0.6065, diagonal 0.3679), plus four axial taps at +-2*sigma along the east and north tangents with weight exp(-2) = 0.1353. All weights are normalized by their sum (5.4393).
- **Premultiplied RGBA:** all four premultiplied channels (R, G, B, A) use the same tap coordinates and weights, so transparent pixels never bleed color.
- **Cost / fuel:** one shader, no passes or buffers, exactly 13 bilinear source samples per channel per pixel (52 bilinear channel reads) regardless of radius; constant cost well within the 200M fuel budget per frame. Caps: Blurriness 0..60 deg, FOV 1..360 x 1..180, sigma taps +-2 sigma.
- **Approximations:** Adobe does not document its convolution kernel or weighting; NinoCut uses the 13-tap truncated Gaussian above with tangent-plane sphere taps (direction offsets re-projected through atan2/asin).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blurriness | float | 10 | 0..60 (deg) | Angular blur radius on the sphere: Gaussian sigma in degrees (0..60, default 10). The kernel spans +-2 sigma along the local tangent basis; 0 is an exact identity. |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | VR frame layout: Monoscopic (one eye fills the whole frame), Stereoscopic Over/Under (left eye = top half, right eye = bottom half) or Stereoscopic Side-by-Side (left eye = left half, right eye = right half). Each eye is mapped independently through its own equirectangular region. |
| horizontal_fov | float | 360 | 1..360 (deg) | Horizontal field of view of each eye in degrees (1..360, default 360). For VR 180 content set 180. |
| vertical_fov | float | 180 | 1..180 (deg) | Vertical field of view of each eye in degrees (1..180, default 180). For VR 180 content set 180. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| gentle | Subtle spherical softening. | blurriness=4 |
| medium | Default all-round 360 VR blur. | blurriness=10 |
| strong | Heavy spherical blur; still only 13 bilinear taps. | blurriness=24 |
| vr180_soft | VR 180 footage (180x180 FOV), soft focus. | blurriness=4, horizontal_fov=180, vertical_fov=180 |
| stereo_ou | Stereoscopic over/under, one eye in each half. | blurriness=8, frame_layout="Stereoscopic Over/Under" |
| stereo_sbs | Stereoscopic side-by-side, one eye in each half. | blurriness=8, frame_layout="Stereoscopic Side-by-Side" |

## Notes

- Frame Layout default Monoscopic; FOV defaults 360 x 180. For VR 180 content set horizontal_fov = 180 and vertical_fov = 180 (both fields are independent).
- Stereo layouts split the frame top/bottom (Over/Under) or left/right (Side-by-Side); the eye regions use the full configured FOV each.
- All parameters except Frame Layout are animatable; blurriness can be keyframed for rack-focus blur on the sphere.
