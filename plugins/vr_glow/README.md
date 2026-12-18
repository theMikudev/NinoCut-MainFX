# VR Glow

NinoCut MainFX effect `com.themikudev.mainfx.vr_glow`, ported from After Effects 27.0.1 Immersive Video -> VR Glow (catalog `fx-native-vr-glow`). Output is `rgba8`, same dimensions, premultiplied RGBA.

VR Glow adds a spherically aware glow to bright regions of VR footage. Luma Threshold selects which areas glow (luma 0.0 black .. 1.0 white), Glow Radius sets the angular size of the halo on the sphere, Glow Brightness and Glow Saturation multiply the glow intensity and color intensity, and Use Tint Color optionally blends a Tint Color into the resulting glow before the glow is screen-composited over the footage.

## Spherical frame mapping and sampling helper

- **Frame Layout:** **Monoscopic** = one eye fills the whole frame (eye region x0=0, y0=0, ew=W, eh=H). **Stereoscopic Over/Under** = two eyes stacked vertically: top half (y < H/2) is the left eye, bottom half (y >= H/2) is the right eye (ew=W, eh=H/2, y0=0 or H/2). **Stereoscopic Side-by-Side** = two eyes side by side: left half (x < W/2) is the left eye, right half (x >= W/2) is the right eye (ew=W/2, eh=H, x0=0 or W/2). Every eye region is processed independently through the same eye-local mapping; stereo eyes never sample each other.
- **Eye-local equirectangular coordinates:** for pixel (x, y), eu = (x - eye_x0 + 0.5) / eye_w and ev = (y - eye_y0 + 0.5) / eye_h (pixel centers).
- **Spherical coordinates:** hfov = radians(clamp(horizontal_fov, 1, 360)), vfov = radians(clamp(vertical_fov, 1, 180)); longitude lon = (eu - 0.5) * hfov, latitude lat = (0.5 - ev) * vfov.
- **Sphere direction and tangent basis:** d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon)); east e = (cos(lon), 0, -sin(lon)); north n = (-sin(lat) sin(lon), cos(lat), -sin(lat) cos(lon)). A tangent offset (te, tn) in radians (east, north) maps to w = d + te*e + tn*n; the tapped sphere point is lat2 = asin(w.y / |w|), lon2 = atan2(w.x, w.z).
- **Back to eye pixels:** u = mod(lon2 / hfov + 0.5, 1) (longitude wrap repeat), v = clamp(0.5 - lat2 / vfov, 0, 1) (latitude clamp), qx = eye_x0 + u * eye_w - 0.5, qy = eye_y0 + clamp(v * eye_h - 0.5, 0, eye_h - 1).
- **Sampling helper:** bilinear filter (filter = 1) at (qx, qy). Longitude uses wrap repeat: in Monoscopic layout the sampler is called with wrap = 1, so the 360-degree frame seam is bilinearly wrapped; in stereoscopic layouts the eye-local longitude already wraps modulo 1, and the half-pixel margin that would straddle the eye seam is clamped to the active eye border (no cross-eye bleeding). Latitude is clamped to the eye row range (wrap = 0), never wrapping or bleeding into the other eye. East-tangent offsets shift longitude by te / cos(lat), so taps automatically contract toward the poles as equirectangular distortion requires. The center tap (0, 0) reproduces the current pixel.

## Effect formula and caps

- **Pass `glow_prep` (rgba32f):** unpremultiplies the source, computes luma L = 0.2126*sr + 0.7152*sg + 0.0722*sb (straight RGB clamped 0..1) and the threshold ramp f = clamp((L - threshold) / max(1 - threshold, 0.001), 0, 1) with threshold = clamp(luma_threshold, 0, 1). Writes straight (sr*f, sg*f, sb*f, alpha 0).
- **Pass `glow_blur` (rgba32f):** 13-tap spherical tangent Gaussian over `glow_prep`, identical kernel to VR Blur: sigma = radians(clamp(glow_radius, 0, 45)); 3x3 grid (i*sigma, j*sigma) weights exp(-0.5*(i^2+j^2)) plus 4 axial taps at +-2*sigma with weight exp(-2) = 0.1353, normalized by the weight sum (5.4393). Taps are sampled from the earlier pass with bilinear filtering and the same eye-local wrap/clamp coordinate helper. If sigma < 0.001 (Glow Radius 0) the pass copies `glow_prep` directly.
- **Glow shaping (final shader):** read the blurred glow G from `glow_blur`, clamp to >= 0; Lg = 0.2126*G.r + 0.7152*G.g + 0.0722*G.b; with s = glow_saturation / 100, C = max(mix(Lg, G, s), 0) per channel (0 = grayscale glow, 1 = original color, 2 = double saturation). If Use Tint Color is on, m = max(C.r, C.g, C.b) and C = mix(C, tint_rgb * m, 0.5) (50% blend toward the tint color scaled by glow value). Then g = clamp(C * (glow_brightness / 100), 0, 1).
- **Screen composite:** out_rgb = clamp(src_premul + g - src_premul * g, 0, out_a); glow alpha ga = clamp(max(g.r, g.g, g.b), 0, 1); out_a = clamp(src_a + ga * (1 - src_a), 0, 1). The screen blend keeps premultiplied RGB <= alpha.
- **Cost / fuel:** `glow_prep` (1 sample) + `glow_blur` (13 bilinear pass samples per channel per pixel, independent of radius; 0 when Glow Radius = 0) + shader (2 pass reads) = at most 13 bilinear taps per channel per pixel in the blur stage; 2 rgba32f passes + shader (3 of 8 allowed). Caps: Glow Radius 0..45 deg, Glow Brightness 0..400%, Glow Saturation 0..200%, Luma Threshold 0..1.
- **Approximations / NinoCut choices:** Adobe does not document numeric defaults, ranges, the threshold ramp, glow kernel, saturation/tint math or blend operation. NinoCut defines: smooth threshold ramp above, 13-tap tangent Gaussian, saturation around luma, 50% tint blend scaled by glow value, brightness as a percentage multiplier, and a screen composite (with glow alpha derived from the max glow channel) instead of a plain add.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| luma_threshold | float | 0.5 | 0..1 | Sources with luma above this threshold glow (0.0 black .. 1.0 white, default 0.5). Glow contribution ramps from 0 at the threshold to full strength at luma 1. |
| glow_radius | float | 10 | 0..45 (deg) | Angular radius of the glow halo on the sphere: Gaussian sigma in degrees (0..45, default 10); the kernel reaches +-2 sigma. |
| glow_brightness | float | 100 | 0..400 (%) | Multiplier on the resulting glow brightness (0..400%, default 100%). |
| glow_saturation | float | 100 | 0..200 (%) | Multiplier on the glow color saturation around its luma (0 = grayscale glow, 100 = original color, 200 = double saturation; default 100%). |
| use_tint_color | bool | false | bool | When on, blends the chosen Tint Color into the resultant glow color (50% mix with tint * glow value). |
| tint_color | color | "#ffcc99" | color | Tint color blended into the glow when Use Tint Color is on. |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | VR frame layout: Monoscopic (one eye fills the whole frame), Stereoscopic Over/Under (left eye = top half, right eye = bottom half) or Stereoscopic Side-by-Side (left eye = left half, right eye = right half). Each eye is mapped independently through its own equirectangular region. |
| horizontal_fov | float | 360 | 1..360 (deg) | Horizontal field of view of each eye in degrees (1..360, default 360). For VR 180 content set 180. |
| vertical_fov | float | 180 | 1..180 (deg) | Vertical field of view of each eye in degrees (1..180, default 180). For VR 180 content set 180. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| soft_halo | Restrained halo around highlights. | luma_threshold=0.6, glow_radius=8, glow_brightness=100, glow_saturation=100 |
| neon_pulse | Wide, bright, saturated neon glow. | luma_threshold=0.35, glow_radius=18, glow_brightness=180, glow_saturation=140 |
| warm_bloom | Warm-tinted bloom using the tint color. | luma_threshold=0.5, glow_radius=12, glow_brightness=130, glow_saturation=100, use_tint_color=true, tint_color="#ffcc99" |
| cinematic_tint | Wide, desaturated amber-tinted cinematic glow. | luma_threshold=0.45, glow_radius=22, glow_brightness=110, glow_saturation=80, use_tint_color=true, tint_color="#ff7a3d" |
| vr180_glow | VR 180 footage (180x180 FOV), tight glow. | luma_threshold=0.55, glow_radius=6, glow_brightness=120, horizontal_fov=180, vertical_fov=180 |
| stereo_ou_glow | Stereoscopic over/under glow. | luma_threshold=0.5, glow_radius=10, glow_brightness=120, frame_layout="Stereoscopic Over/Under" |

## Notes

- Defaults (NinoCut): Luma Threshold 0.5, Glow Radius 10 deg, Glow Brightness 100%, Glow Saturation 100%, Use Tint Color off, Tint Color #ffcc99, Frame Layout Monoscopic, FOV 360 x 180.
- For VR 180 content set horizontal_fov = 180 and vertical_fov = 180. Stereo layouts blur each eye only inside its own region.
- All scalar controls (including Glow Radius and the FOV fields) are animatable.
