# VR De-Noise

NinoCut MainFX effect `com.themikudev.mainfx.vr_de_noise` (directory `vr_de_noise`), ported from After Effects 27.0.1 Immersive Video -> VR De-Noise (catalog `fx-native-vr-de-noise`). Output is `rgba8`, same dimensions, premultiplied RGBA.

VR De-Noise reduces noise in VR footage with a spherically aware filter. Noise Type chooses between random-valued noise (edge-preserving 3x3 bilateral smoothing) and salt-and-pepper speckles (5-tap cross median impulse rejection), and Noise Level tells the effect how strong the input noise is, which sets the filter range/threshold from exact identity at 0% to maximum smoothing at 100%. All neighbor taps are placed on the sphere tangent basis at one equirectangular eye-pixel spacing, so the filter is consistent across latitude and across eye seams.

## Spherical frame mapping and sampling helper

- **Frame Layout:** **Monoscopic** = one eye fills the whole frame (eye region x0=0, y0=0, ew=W, eh=H). **Stereoscopic Over/Under** = two eyes stacked vertically: top half (y < H/2) is the left eye, bottom half (y >= H/2) is the right eye (ew=W, eh=H/2, y0=0 or H/2). **Stereoscopic Side-by-Side** = two eyes side by side: left half (x < W/2) is the left eye, right half (x >= W/2) is the right eye (ew=W/2, eh=H, x0=0 or W/2). Every eye region is processed independently through the same eye-local mapping; stereo eyes never sample each other.
- **Eye-local equirectangular coordinates:** for pixel (x, y), eu = (x - eye_x0 + 0.5) / eye_w and ev = (y - eye_y0 + 0.5) / eye_h (pixel centers).
- **Spherical coordinates:** hfov = radians(clamp(horizontal_fov, 1, 360)), vfov = radians(clamp(vertical_fov, 1, 180)); longitude lon = (eu - 0.5) * hfov, latitude lat = (0.5 - ev) * vfov.
- **Sphere direction and tangent basis:** d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon)); east e = (cos(lon), 0, -sin(lon)); north n = (-sin(lat) sin(lon), cos(lat), -sin(lat) cos(lon)). A tangent offset (te, tn) in radians (east, north) maps to w = d + te*e + tn*n; the tapped sphere point is lat2 = asin(w.y / |w|), lon2 = atan2(w.x, w.z).
- **Back to eye pixels:** u = mod(lon2 / hfov + 0.5, 1) (longitude wrap repeat), v = clamp(0.5 - lat2 / vfov, 0, 1) (latitude clamp), qx = eye_x0 + u * eye_w - 0.5, qy = eye_y0 + clamp(v * eye_h - 0.5, 0, eye_h - 1).
- **Sampling helper:** bilinear filter (filter = 1) at (qx, qy). Longitude uses wrap repeat: in Monoscopic layout the sampler is called with wrap = 1, so the 360-degree frame seam is bilinearly wrapped; in stereoscopic layouts the eye-local longitude already wraps modulo 1, and the half-pixel margin that would straddle the eye seam is clamped to the active eye border (no cross-eye bleeding). Latitude is clamped to the eye row range (wrap = 0), never wrapping or bleeding into the other eye. East-tangent offsets shift longitude by te / cos(lat), so taps automatically contract toward the poles as equirectangular distortion requires. The center tap (0, 0) reproduces the current pixel.

## Effect formula and caps

- **Working color:** straight RGB C = clamp(rgb / alpha), alpha = 0 gives C = 0; alpha itself is preserved. Results are re-premultiplied with the original alpha.
- **Noise Level:** lvl = clamp(noise_level, 0, 100) / 100. lvl < 0.0001 is an exact identity (RGBA copied).
- **Spherical neighbor taps:** one eye pixel in longitude/latitude corresponds to tangent offsets east/west = +-cos(lat) * (hfov / eye_w) and north/south = +- (vfov / eye_h). The center pixel comes directly from the current pixel (no resample needed; center tap is exact).
- **Random Valued (bilateral, 9 taps = center + 8 neighbors):** i, j in {-1, 0, 1}; tangent offsets te = i * cos(lat) * (hfov / eye_w), tn = j * (vfov / eye_h). Spatial weight ws = exp(-0.5 * (i^2 + j^2)) (center 1, axial 0.6065, diagonal 0.3679); range sigma sig = 0.02 + 0.48 * lvl (0.02 at 0%, 0.14 at 25%, 0.50 at 100%); luma L = 0.2126*R + 0.7152*G + 0.0722*B (straight); range weight wc = exp(-(L_neighbor - L_center)^2 / (2 * sig^2)). Total weight w = ws * wc * (alpha_neighbor > 0.00001 ? 1 : 0), so transparent neighbors never contribute. Output straight RGB = sum(w * C_neighbor) / sum(w) over the 9 taps; re-premultiplied by the original alpha. At Noise Level 0 the tiny range sigma leaves only the center pixel weighted, so the result is the identity. 9 bilinear source samples per channel per pixel.
- **Salt-and-Pepper (5-tap spherical cross median):** the center pixel plus its four axial spherical neighbors (east/west at tangent offset +-cos(lat) * (hfov / eye_w), north/south at +- (vfov / eye_h), i.e. one equirectangular eye pixel of longitude/latitude spacing) give 5 straight RGB samples per channel; neighbors with alpha <= 0.00001 fall back to the center straight color. The per-channel median is the 3rd value after a full 5-element sorting network (9 compare-exchanges per channel). Outlier threshold tau = clamp(1 - 0.8 * lvl, 0, 1) (1.0 at 0%, 0.80 at 25%, 0.60 at 50%, 0.20 at 100%); per channel d = |C - median| and replacement blend k = clamp((d - tau) / 0.05, 0, 1); output = mix(C, median, k). At Noise Level 0 tau = 1.0 so nothing is replaced (identity). 4 bilinear source samples per channel per pixel (center is free).
- **Cost / fuel:** one shader, no passes, no buffers. Random Valued = 9 bilinear source samples per channel per pixel; Salt-and-Pepper = 4 bilinear source samples per channel per pixel plus a fixed 3 x 9-comparator sorting network. Both are constant cost and well inside the 200M fuel budget per frame (a buffer/loop-based 9-value counting median was rejected because its buffer accesses exhausted the fuel budget at 64x64). Caps: Noise Level 0..100%, at most 9 taps (3x3), FOV 1..360 x 1..180.
- **Approximations / NinoCut choices:** Adobe does not document the internal denoise algorithm, defaults or ranges for Noise Level and Noise Type, and the consulted official page spells the second option "Slat-and-Pepper speckles"; NinoCut normalizes it to "Salt-and-Pepper" and defines Noise Level (0..100, default 25) as the assumed noise amplitude driving the bilateral range sigma or median outlier threshold above. Salt-and-Pepper uses the 5-tap cross median (rather than a full 3x3 median) to stay within the fuel budget.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| noise_type | enum | "Random Valued" | Random Valued, Salt-and-Pepper | Type of noise to remove: Random Valued (continuous random-valued noise, 3x3 spherical bilateral smoothing) or Salt-and-Pepper (impulse speckles, 5-tap spherical cross median replacement). After Effects documents the second option as "Slat-and-Pepper speckles" (typo); NinoCut uses "Salt-and-Pepper". |
| noise_level | float | 25 | 0..100 (%) | Assumed input noise level 0..100% (default 25). 0 is an exact identity. Random Valued: range sigma = 0.02 + 0.48*level. Salt-and-Pepper: outlier threshold tau = 1 - 0.8*level. |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | VR frame layout: Monoscopic (one eye fills the whole frame), Stereoscopic Over/Under (left eye = top half, right eye = bottom half) or Stereoscopic Side-by-Side (left eye = left half, right eye = right half). Each eye is mapped independently through its own equirectangular region. |
| horizontal_fov | float | 360 | 1..360 (deg) | Horizontal field of view of each eye in degrees (1..360, default 360). For VR 180 content set 180. |
| vertical_fov | float | 180 | 1..180 (deg) | Vertical field of view of each eye in degrees (1..180, default 180). For VR 180 content set 180. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| light_clean | Light random-valued cleanup. | noise_type="Random Valued", noise_level=10 |
| medium_clean | Default random-valued denoise. | noise_type="Random Valued", noise_level=25 |
| heavy_clean | Strong random-valued denoise. | noise_type="Random Valued", noise_level=60 |
| salt_and_pepper_light | Removes strong impulsive speckles only. | noise_type="Salt-and-Pepper", noise_level=25 |
| salt_and_pepper_strong | Aggressive impulse/speckle removal. | noise_type="Salt-and-Pepper", noise_level=60 |
| vr180_clean | VR 180 footage (180x180 FOV), light random denoise. | noise_type="Random Valued", noise_level=20, horizontal_fov=180, vertical_fov=180 |
| stereo_sbs_clean | Stereoscopic side-by-side random-valued denoise. | noise_type="Random Valued", noise_level=25, frame_layout="Stereoscopic Side-by-Side" |

## Notes

- Defaults (NinoCut): Noise Type Random Valued, Noise Level 25%, Frame Layout Monoscopic, FOV 360 x 180.
- For VR 180 content set horizontal_fov = 180 and vertical_fov = 180. Stereo layouts filter each eye independently inside its own half of the frame.
- Noise Level, Horizontal Field of View and Vertical Field of View are animatable; Noise Type and Frame Layout are not.
