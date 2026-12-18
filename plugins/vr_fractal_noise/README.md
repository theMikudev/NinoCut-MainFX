# VR Fractal Noise

NinoCut MainFX effect `com.themikudev.mainfx.vr_fractal_noise`, ported from After Effects 27.0.1 Immersive Video -> VR Fractal Noise (catalog `fx-native-vr-fractal-noise`). Output is `rgba8`, same dimensions, premultiplied RGBA.

VR Fractal Noise generates spherically aware fractal noise over VR footage. Instead of evaluating 2D fractal noise in flat pixel coordinates, the noise is evaluated in 3D at the unit sphere direction of each eye pixel, so the generated pattern is seamless across the equirectangular longitude seam, has no polar pinching singularity in the noise domain and stays attached to the sphere when the view rotates. It offers the documented Fractal Type (Basic, Turbulent Sharp, Max, Strings), Contrast, Brightness, Invert, Complexity, Evolution, the Transform group (Scale, Tilt X, Pan Y, Roll Z), the Sub settings group (Sub Influence, Sub Scaling, Sub Tilt, Sub Pan, Sub Roll), Random Speed, Opacity, Blend Mode, Frame Layout and Horizontal/Vertical Field of View.

## Spherical frame mapping and sampling helper

- **Frame Layout:** **Monoscopic** = one eye fills the whole frame (eye region x0=0, y0=0, ew=W, eh=H). **Stereoscopic Over/Under** = two eyes stacked vertically: top half (y < H/2) is the left eye, bottom half (y >= H/2) is the right eye (ew=W, eh=H/2, y0=0 or H/2). **Stereoscopic Side-by-Side** = two eyes side by side: left half (x < W/2) is the left eye, right half (x >= W/2) is the right eye (ew=W/2, eh=H, x0=0 or W/2). Every eye region is processed independently through the same eye-local mapping; stereo eyes never sample each other.
- **Eye-local equirectangular coordinates:** for pixel (x, y), eu = (x - eye_x0 + 0.5) / eye_w and ev = (y - eye_y0 + 0.5) / eye_h (pixel centers).
- **Spherical coordinates:** hfov = radians(clamp(horizontal_fov, 1, 360)), vfov = radians(clamp(vertical_fov, 1, 180)); longitude lon = (eu - 0.5) * hfov, latitude lat = (0.5 - ev) * vfov.
- **Sphere direction and tangent basis:** d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon)); east e = (cos(lon), 0, -sin(lon)); north n = (-sin(lat) sin(lon), cos(lat), -sin(lat) cos(lon)). A tangent offset (te, tn) in radians (east, north) maps to w = d + te*e + tn*n; the tapped sphere point is lat2 = asin(w.y / |w|), lon2 = atan2(w.x, w.z).
- **Back to eye pixels:** u = mod(lon2 / hfov + 0.5, 1) (longitude wrap repeat), v = clamp(0.5 - lat2 / vfov, 0, 1) (latitude clamp), qx = eye_x0 + u * eye_w - 0.5, qy = eye_y0 + clamp(v * eye_h - 0.5, 0, eye_h - 1).
- **Sampling helper:** bilinear filter (filter = 1) at (qx, qy). Longitude uses wrap repeat: in Monoscopic layout the sampler is called with wrap = 1, so the 360-degree frame seam is bilinearly wrapped; in stereoscopic layouts the eye-local longitude already wraps modulo 1, and the half-pixel margin that would straddle the eye seam is clamped to the active eye border (no cross-eye bleeding). Latitude is clamped to the eye row range (wrap = 0), never wrapping or bleeding into the other eye. East-tangent offsets shift longitude by te / cos(lat), so taps automatically contract toward the poles as equirectangular distortion requires. The center tap (0, 0) reproduces the current pixel.

## Effect formula and caps

- **Direction input:** each eye pixel yields the unit sphere direction d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon)) from the shared frame mapping above.
- **Transform (Scale, Tilt, Pan, Roll):** the direction is rotated in radians: roll about Z (x1 = dx cos r - dy sin r, y1 = dx sin r + dy cos r, z1 = dz), then tilt about X (y2 = y1 cos t - z1 sin t, z2 = y1 sin t + z1 cos t, x2 = x1), then pan about Y (x3 = x2 cos p + z2 sin p, y3 = y2, z3 = -x2 sin p + z2 cos p). Scale sets s = clamp(scale, 5, 500) / 100 and base frequency freq = 2.5 / s (at Scale 100 the noise grid spans 2.5 lattice cells per sphere radius, i.e. one noise cell is roughly 0.4 rad = 23 degrees of arc); the base noise point is p = rotated_direction * freq.
- **Evolution (closed loop):** Evolution is measured in revolutions. The base noise point orbits about the Z axis through the offset point (2.2, 0, 0) in noise space by angle a = 2*pi*evolution: p.x = 2.2 + (p0.x - 2.2) cos a - p0.y sin a, p.y = (p0.x - 2.2) sin a + p0.y cos a, p.z = p0.z. Because the orbit is a rotation by whole turns of 2*pi, Evolution e and e + 1 sample the exact same point: keyframing Evolution from 0 to 1 gives a seamless cyclic loop (default 0, range 0..10 revolutions).
- **Random Speed:** T = (clamp(random_speed, 0, 100) / 100) * time * 2.0. Octave k adds drift (1 + 0.35*k) * T * (0.31, 0.53, 0.71) to its 3D noise coordinates, giving deterministic per-octave particle motion driven by the frame time (0 at frame 0). It is independent of Evolution.
- **3D value noise:** vn3(q, seed) = trilinear blend of hash3 at the 8 integer cell corners (hash3 offset by seed: cx + seed*0.731 + 11.3, cy + seed*0.517 + 5.9, cz + seed*0.373 + 2.7) with the quintic fade t^3 (t (6t - 15) + 10) applied per axis. Range is [0, 1].
- **Octaves (Complexity):** octs = clamp(round(complexity), 1, 5) (default 4, capped at 5 for the fuel budget). Octave k = 0..octs-1 samples (p.x * 2^k + 1.7k + drift, p.y * 2^k + 2.3k + drift, p.z * 2^k + 3.1k + drift) with seed 3.7 + 13.37k and weight w_k = 0.5^k; the frequency doubles and the weight halves per octave.
- **Fractal Types (per-octave value n from vn3):**
  - **Basic:** v = n; result = sum(w_k v_k) / sum(w_k).
  - **Turbulent Sharp:** v = (1 - |2n - 1|)^2; result = sum(w_k v_k) / sum(w_k).
  - **Max:** v = 1 - |2n - 1|; result = max over octaves of v_k (no weighting).
  - **Strings:** v = 0.5 + 0.5 * sin(4*pi*(n - 0.5)); result = sum(w_k v_k) / sum(w_k).
- **Sub settings:** inf = clamp(sub_influence, 0, 100) / 100 (default 50%). When inf > 0.0001 a second layer is evaluated: its direction is rotated with the main angles plus (sub_tilt, sub_pan, sub_roll), its frequency is freq / max(sub_scaling / 100, 0.01) (Sub Scaling 50% = 2x frequency = half-size features, 200% = half frequency), and it uses the same Evolution orbit, Random Speed drift and fractal type. The sub layer is capped at 2 octaves (min(octs, 2)) for fuel, uses seed 3.7 + 57 + 13.37k, and is combined as v = mix(main, sub, inf). Sub Influence 0 skips the sub layer completely (no extra noise evaluations).
- **Invert, Contrast, Brightness:** if Invert is on, v = 1 - v; then v = clamp((v - 0.5) * (contrast/100) + 0.5 + brightness/100, 0, 1) with contrast clamped 0..400% and brightness clamped -100..+100%.
- **Opacity and Blend Mode:** generated grayscale color Cs = v, generated alpha pa = opacity/100. **None** outputs (v*pa, v*pa, v*pa, pa). All other modes composite over the original premultiplied source (ab = source alpha, Cb = straight source RGB, src = premultiplied source): co = pa*Cs*(1 - ab) + src*(1 - pa) + pa*ab*B(Cb, Cs), ao = pa + ab*(1 - pa). B is Normal Cs, Add Cb + Cs, Screen Cb + Cs - Cb*Cs, Multiply Cb*Cs, Overlay Cb < 0.5 ? 2*Cb*Cs : 1 - 2*(1 - Cb)*(1 - Cs), Darken min(Cb, Cs), Lighten max(Cb, Cs), Soft Light (W3C pegtop/cubic), Hard Light (Overlay with Cb/Cs swapped), Difference |Cb - Cs|. Final RGB is clamped 0..1 and alpha clamped 0..1.
- **Cost / fuel:** single shader, no passes or buffers. Each pixel evaluates at most 7 octaves of 3D value noise (5 main + 2 sub = 56 hash3 lattice corners), plus closed-form rotation/orbit math. Caps: Complexity 1..5 octaves, sub layer 2 octaves, Scale 5..500%, FOV 1..360 x 1..180.
- **Approximations / NinoCut choices:** Adobe does not document the fractal noise algorithm, numeric defaults, ranges or the internal blend list for VR Fractal Noise. NinoCut defines the 3D value-noise fbm, four fractal type formulas, Evolution orbit loop, Random Speed drift, sub-layer formula above and defaults: Fractal Type Basic, Contrast 100%, Brightness 0%, Invert off, Complexity 4, Evolution 0, Scale 100%, Tilt/Pan/Roll 0, Sub Influence 50%, Sub Scaling 50%, Sub Tilt/Pan/Roll 0, Random Speed 0%, Opacity 100%, Blend Mode Normal, Frame Layout Monoscopic, FOV 360 x 180.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| fractal_type | enum | "Basic" | Basic, Turbulent Sharp, Max, Strings | Fractal pattern: Basic (smooth fbm clouds), Turbulent Sharp (ridged (1-/2n-1/)^2 bright filaments), Max (maximum of folded octaves 1-/2n-1/), Strings (banded sine-folded strings). |
| contrast | float | 100 | 0..400 (%) | Contrast of the fractal noise around 0.5: v = (v - 0.5) * contrast/100 + 0.5 (0..400%, default 100%). |
| brightness | float | 0 | -100..100 (%) | Brightness offset added to the fractal noise: + brightness/100 (-100..100%, default 0%). |
| invert | bool | false | bool | Inverts the noise color channels (v = 1 - v) before contrast and brightness. |
| complexity | float | 4 | 1..5 | Number of fractal octaves, rounded and clamped to 1..5 (default 4). Higher values add finer detail; capped at 5 for the fuel budget. |
| evolution | float | 0 | 0..10 (rev) | Evolution cycling in revolutions (default 0). The noise sample point orbits the noise field; every whole revolution repeats exactly (0 -> 1 keyframe = seamless loop). |
| scale | float | 100 | 5..500 (%) | Overall size of the fractals on the sphere (5..500%, default 100%). Higher values produce larger fractals; base frequency = 2.5 / (scale/100). |
| tilt | float | 0 | -360..360 (deg) | Rotation of the sphere noise pattern around the X axis in degrees (-360..360, default 0). |
| pan | float | 0 | -360..360 (deg) | Rotation of the sphere noise pattern around the Y axis in degrees (-360..360, default 0). |
| roll | float | 0 | -360..360 (deg) | Rotation of the sphere noise pattern around the Z axis in degrees (-360..360, default 0). |
| sub_influence | float | 50 | 0..100 (%) | Blend weight of the sub-scaled fractal layer: v = mix(main, sub, sub_influence/100) (0..100%, default 50%). 0 skips the sub layer. |
| sub_scaling | float | 50 | 1..200 (%) | Scale of the sub-layer features relative to the main layer (1..200%, default 50%). 50% = twice the frequency = half-size features; 200% = half frequency. |
| sub_tilt | float | 0 | -360..360 (deg) | Additional X-axis rotation applied to the sub-layer only (-360..360, default 0). |
| sub_pan | float | 0 | -360..360 (deg) | Additional Y-axis rotation applied to the sub-layer only (-360..360, default 0). |
| sub_roll | float | 0 | -360..360 (deg) | Additional Z-axis rotation applied to the sub-layer only (-360..360, default 0). |
| random_speed | float | 0 | 0..100 (%) | Speed of deterministic fractal-particle drift over time: drift T = (random_speed/100) * time * 2.0 added along (0.31, 0.53, 0.71) per octave, scaled by (1 + 0.35*k) (default 0%). |
| opacity | float | 100 | 0..100 (%) | Opacity of the generated noise layer (0..100%, default 100%). |
| blend_mode | enum | "Normal" | None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference | How the generated grayscale fractal noise layer composites with the footage: None outputs the noise alone; Normal/Add/Screen/Multiply/Overlay/Darken/Lighten/Soft Light/Hard Light/Difference blend it over the source at Opacity. |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | VR frame layout: Monoscopic (one eye fills the whole frame), Stereoscopic Over/Under (left eye = top half, right eye = bottom half) or Stereoscopic Side-by-Side (left eye = left half, right eye = right half). Each eye is mapped independently through its own equirectangular region. |
| horizontal_fov | float | 360 | 1..360 (deg) | Horizontal field of view of each eye in degrees (1..360, default 360). For VR 180 content set 180. |
| vertical_fov | float | 180 | 1..180 (deg) | Vertical field of view of each eye in degrees (1..180, default 180). For VR 180 content set 180. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| basic_clouds | Default smooth fbm clouds with extra contrast. | fractal_type="Basic", contrast=120, complexity=4 |
| sharp_turbulence | Thin bright turbulent filaments at max complexity. | fractal_type="Turbulent Sharp", contrast=140, complexity=5 |
| max_nebula | Bright cloudy max-fractal nebula. | fractal_type="Max", complexity=4, brightness=10 |
| strings_flow | Flowing banded strings with evolved orbit and roll. | fractal_type="Strings", complexity=3, evolution=0.35, scale=80, roll=20 |
| stereo_sbs_tilted | Stereoscopic side-by-side tilted noise with offset sub layer. | frame_layout="Stereoscopic Side-by-Side", tilt=25, pan=-20, roll=15, sub_scaling=35, sub_pan=10, sub_influence=60 |
| vr180_screen | VR 180 footage, screen-blended noise at 60% opacity. | horizontal_fov=180, vertical_fov=180, blend_mode="Screen", opacity=60, contrast=130 |

## Notes

- For VR 180 content set horizontal_fov = 180 and vertical_fov = 180. Stereo layouts evaluate each eye independently from its own eye-local sphere direction.
- The noise pattern is evaluated on the sphere, so the longitude seam (left/right frame border in Monoscopic, eye borders in stereo) is inherently continuous with no extra wrap taps; the noise has no visible pole pinch because sampling happens on the unit sphere, not in UV space.
- Evolution 0 -> 1 keyframed with linear interpolation loops exactly. Random Speed animates automatically from frame time (no keyframes needed).
- All controls except Fractal Type, Invert, Blend Mode and Frame Layout are animatable.
