# VR Digital Glitch

NinoCut MainFX effect `com.themikudev.mainfx.vr_digital_glitch` — After Effects 27.0.1 Immersive Video **VR Digital Glitch** (spherically aware glitch bundle: RGB split, geometry distortion, transforms, sub-settings and noise).

## Function

Applies a deterministic digital glitch to VR footage, concentrated around a movable Point of Interest with adjustable POI Scale and Aspect Ratio. It combines Geometry Distortion X/Y/Z, Color Distortion (RGB split), Distortion Complexity/Rate/Evolution, Color Evolution, artifact Scale/Translate X/Y/Z, a sub-scaled distortion sublayer (Sub Influence/Sub Scaling), a noise overlay (Noise Strength/Quantity/Scale/Evolution/Cycle Speed/Color Noise), Random Speed and shared Frame Layout / Field of View controls. After Effects renders this effect on the GPU (OpenCL); NinoCut computes it deterministically per pixel and frame in WASM.

## Spherical model (NinoCut)

These VR plugins mirror the controls of the Adobe After Effects 27.0.1 Immersive Video effects, whose internal GPU math is undocumented; the formulas below are NinoCut definitions and are shared by the whole VR batch:

- **Frame Layout** splits the output frame into eye views. `Monoscopic`: one view spanning the whole frame. `Stereoscopic Over/Under`: left eye = top half, right eye = bottom half. `Stereoscopic Side-by-Side`: left eye = left half, right eye = right half. Every eye is processed independently at half-frame resolution on its own source half; stereo halves never bleed into each other.
- **Eye UV**: for pixel (x, y) inside an eye view of size (eyeW, eyeH) with origin (offX, offY), local pixel (lx, ly) = (x - offX, y - offY) and `u = (lx + 0.5) / eyeW`, `v = (ly + 0.5) / eyeH`.
- **Angles**: `lon = (u - 0.5) * radians(HFOV)`, `lat = (0.5 - v) * radians(VFOV)`. Defaults HFOV = 360 degrees, VFOV = 180 degrees (full equirectangular). For VR 180 content set both to 180.
- **Sphere direction** (Y up, +Z forward, right-handed): `d = (cos(lat) * sin(lon), sin(lat), cos(lat) * cos(lon))`. Center of the eye (u = 0.5, v = 0.5) looks along +Z.
- **Inverse mapping**: `lon2 = atan2(dx, dz)`, `lat2 = asin(clamp(dy, -1, 1))`, `u2 = lon2 / radians(HFOV) + 0.5`, `v2 = 0.5 - lat2 / radians(VFOV)`.
- **Sampling**: source is sampled bilinear (premultiplied RGBA8) at absolute continuous pixel coordinates `(offX + clamp(u2 * eyeW - 0.5, 0, eyeW - 1), offY + clamp(v2 * eyeH - 0.5, 0, eyeH - 1))`. Longitude `u2` repeats/wraps via floor modulo (`mod(u2, 1)`); latitude `v2` clamps to 0..1. With zero rotation and 360x180 FOV the mapping is pixel-exact identity (each output pixel samples the same input pixel).
- **Caps and approximations**: all effects are closed-form, deterministic per pixel/frame, use no extra inputs, no passes and no buffers, output premultiplied `rgba8` at source dimensions, and stay well inside the 200M/frame fuel budget (a handful of trig/noise calls and at most 4 bilinear taps per pixel). Adobe renders these effects on the GPU at 8/16/32 bpc; NinoCut computes in f32 and outputs RGBA8.

### Glitch formulas (NinoCut definition)

- **POI mask**: eye-local offset from `point_of_interest` is aspect-warped by `kx = 2^(0.75 * ar)`, `ky = 2^(-0.75 * ar)` with `ar = POI Aspect Ratio / 100` (negative = wide/short, positive = narrow/tall), then `d = hypot((u - poix) * kx, (v - poiy) * ky) / sqrt(2)`. For `POI Scale >= 99.9` the mask is 1 everywhere (entire view); otherwise with `r = POI Scale / 100`, `poi = 1 - smoothstep(0.7 * r, r, d)`.
- **Global gate**: `amp = MasterAmplitude / 100 * poi`; `rnd` is 1 when Random Speed is 0, otherwise `mix(1, 0.2 + 1.6 * hash3(blockX, blockY, time * (3 + 24 * rs) + 4 * rs), rs)` with `rs = Random Speed / 100`. This multiplies geometry distortion and RGB split (the noise overlay is scaled by `amp` only).
- **Noise field**: sphere direction `D = (dx, dy, dz)` (seamless across the longitude seam) scaled by `freq = 1.6 * DistortionComplexity`, divided by `Scale X/Y/Z / 100`, shifted by `Translate X/Y/Z * 0.03` and evolution offsets `phaseG * (1.7, 1.1, 2.3)`; `n1, n2, n3` are three `noise3` lookups (seeds 11, 29, 47) with `n3` at `Sub Scaling / 100` for the sublayer. `ngx = mix(n1, 0.55 n1 + 0.45 n3, SubInfluence / 100)`, likewise `ngy` from `n2`.
- **Distortion Rate (coverage)**: `rate = DistortionRate / 100`. Smooth gate `clamp((ngx - (1 - rate)) / 0.12 + 0.5, 0, 1)`; angular block gate `step(1 - rate, blockHash)` on a grid of `complexity * 4` longitude by `complexity * 3` latitude cells; `active = max(smoothGate, 0.85 * blockGate) * amp * rnd`. At Rate 0 no geometry/color distortion occurs; at 100 the entire field is active.
- **Geometry distortion**: longitude offset `((ngx - 0.5) * 0.9 + (blockHash - 0.5) * 0.9) * GeometryX/100 * 0.35 * active`; latitude offset `((ngy - 0.5) * 0.9 + (blockHash2 - 0.5) * 0.5) * GeometryY/100 * 0.28 * active`; depth zoom `1 + (n3 - 0.5) * 0.7 * GeometryZ/100 * active` scales longitude/latitude around the eye-forward axis. Result is clamped to +-90 degrees latitude.
- **RGB split**: color noise `nc = noise3(0.7 * q + (21, 17, 5) + ColorEvolutionPhase * 2.1, seed 61)`; `split = ColorDistortion/100 * 0.40 * active * (0.35 + 0.65 * nc)`; red samples `lon + split * (0.6 + 0.4 * sway)`, blue samples `lon - split * (0.6 - 0.4 * sway)`, green samples the distorted coordinate; `sway = sin(phaseC * 2pi + nc * 2pi)`. Alpha comes from the green sample. Three source bilinear taps (R, G, B) + alpha at the green coordinate.
- **Evolution**: `phaseG = time * DistortionEvolution * 0.07`, `phaseC = time * ColorEvolution * 0.09`, `phaseN = NoiseEvolution * 0.05 + time * NoiseCycleSpeed * 0.06` (time in seconds = frame / fps). All three evolutions are time-driven speeds (0 = static), unlike AE's undocumented internal evolution loop.
- **Noise overlay**: noise cell index `floor(D * (14 / (NoiseScale / 100)) * 3 + translate * 4 + 50)`; three hash3 values per cell (phases shifted by `phaseN`): density gate `smoothstep(1 - quantity - 0.03, 1 - quantity + 0.03, h1)`, amplitude `gate * NoiseStrength/100 * amp`. Monochrome adds `amt * h2` to RGB; Color Noise adds different red/blue hashes and a lifted green. Noise is added premultiplied (scaled by source alpha and clamped to alpha).
- **Identity**: `Master Amplitude = 0` reproduces the source pixel-exactly; with `Distortion Rate = 0` and `Noise Strength = 0` the output is also pixel-exact identity; the Rate gate and all distortion terms vanish at Rate 0.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | Frame layout of the VR footage: Monoscopic (one view), Stereoscopic Over/Under (left eye top half, right eye bottom half) or Stereoscopic Side-by-Side (left eye left half, right eye right half). Each eye is processed independently. |
| point_of_interest | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Central location of the glitch in normalized eye-local UV (0..1); keyframeable to move the effect center. |
| poi_scale | float | 100 | 0..100 (percent) | Scaling of the effect from the Point of Interest. 100 applies the effect to the entire eye view; lower values restrict it to part of the footage with a soft edge (full inside 70% of the radius, zero at the scale radius). |
| poi_aspect_ratio | float | 0 | -100..100 (percent) | Aspect ratio of the Point of Interest region. Negative values make it wide and short (minimum -100); positive values make it narrow and tall (maximum 100). |
| master_amplitude | float | 100 | 0..100 (percent) | Overall threshold of every effect setting: 100 keeps all settings as set, 0 scales geometry distortion, RGB split and noise back to zero (source unchanged). |
| color_distortion | float | 20 | 0..100 (percent) | Strength of RGB channel separation (red/blue split driven by Color Evolution and noise) in the glitch. |
| geometry_distortion_x | float | 25 | 0..100 (percent) | Amount of spherical geometry distortion along the X axis (longitude offsets). Adjust together with Distortion Rate. |
| geometry_distortion_y | float | 15 | 0..100 (percent) | Amount of spherical geometry distortion along the Y axis (latitude offsets). |
| geometry_distortion_z | float | 0 | 0..100 (percent) | Depth-axis distortion: radial angular zoom modulation around the eye-forward axis. |
| distortion_complexity | float | 4 | 1..12 (subdivisions) | Subdivision of the distortion areas: higher values give finer distortion and smaller glitch blocks, lower values give blockier distortion. |
| distortion_rate | float | 50 | 0..100 (percent) | Amount/coverage of distortion on the footage: 100 covers the entire view in distortion, 0 produces no geometry or color distortion. |
| distortion_evolution | float | 0 | -100..100 (cycles/s x 0.07) | Cycling animation of the geometry distortion over time (phase = time * value * 0.07 noise units). Higher absolute values glitch faster; set > 0 for automatic motion. |
| color_evolution | float | 0 | -100..100 (cycles/s x 0.09) | Animates the RGB color distortion over time (phase = time * value * 0.09); shifts the direction and balance of the red/blue split. |
| scale_x | float | 100 | 10..400 (percent) | Scales distortion artifacts along the X axis (noise frequency divisor: higher = larger horizontal artifacts). |
| scale_y | float | 100 | 10..400 (percent) | Scales distortion artifacts along the Y axis. |
| scale_z | float | 100 | 10..400 (percent) | Scales distortion artifacts along the depth (Z) axis. |
| translate_x | float | 0 | -100..100 (units) | Moves the distortion field around the footage along X. |
| translate_y | float | 0 | -100..100 (units) | Moves the distortion field around the footage along Y. |
| translate_z | float | 0 | -100..100 (units) | Moves the distortion field around the footage along the depth axis. |
| sub_influence | float | 25 | 0..100 (percent) | Influence of the sub-scaled noise sublayer on the visible distortion (subdivides the distortion detail). |
| sub_scaling | float | 200 | 25..800 (percent) | Frequency scale of the sublayer relative to the base distortion field (higher = finer subdivision). |
| noise_strength | float | 25 | 0..100 (percent) | Opacity/amplitude of the digital noise overlay visible on the footage. |
| noise_quantity | float | 25 | 0..100 (percent) | Density of the noise: fraction of noise cells that light up. |
| noise_scale | float | 100 | 10..800 (percent) | Size of the noise cells (higher = larger noise; base frequency 14 / (Noise Scale / 100) on sphere direction). |
| noise_evolution | float | 0 | -100..100 (cycles x 0.05) | Phase offset of the noise field (cycles * 0.05) so the noise can be evolved/keyframed. |
| noise_cycle_speed | float | 0 | 0..100 (cycles/s x 0.06) | Automatic cycling speed of the noise over time (phase += time * speed * 0.06). Faster cycles produce faster noise animation. This is the documented "Quantity settings" cycle speed. |
| color_noise | bool | false | bool | Turns the noise colorized (separate red/green/blue hash channels) instead of monochrome. |
| random_speed | float | 0 | 0..100 (percent) | Random application of the glitch: randomly re-rolls per-block glitch amplitude over time (hash animation rate 3 + 24 * speed per second). |
| horizontal_fov | float | 360 | 30..360 (degrees) | Horizontal angular extent of the equirectangular frame. 360 = full sphere; set to 180 (with Vertical Field of View 180) for VR 180 footage. |
| vertical_fov | float | 180 | 30..180 (degrees) | Vertical angular extent of the equirectangular frame. 180 = pole to pole; set to 180 for VR 180 footage. |

## Presets

- `classic` — Balanced default glitch: mild RGB split, medium distortion coverage, light noise.
- `heavy_rgb` — Wide, animated red/blue separation with high distortion coverage.
- `block_corruption` — Low complexity blocky corruption across the entire view with stretched horizontal blocks.
- `noise_storm` — Dense animated colorized digital noise with subtle distortion.
- `subtle_flicker` — Low-amplitude intermittent glitch driven by Random Speed and slow Distortion Evolution.
- `poi_spotlight` — Wide, short POI region limited to 30% scale with strong distortion inside.
- `animated_evolution` — Continuously animating geometry, color and noise evolutions with random flicker.
- `stereo_sbs_vr180` — VR 180 Side-by-Side stereo layout with a narrow POI region and moderate glitch.

## Notes, caps and approximations

- Adobe documents the controls and their qualitative meaning (POI scale/aspect, master amplitude, distortion groups, sub settings, noise group, Random Speed and FOV defaults 360x180 / 180x180 for VR180) but not the internal glitch algorithm. NinoCut implements them with 3D value noise on the sphere direction, angular block hashes, split formulas and hashed digital noise as documented above.
- Parameter caps: POI Scale 0..100 (100 = entire footage), POI Aspect Ratio -100..100, Master Amplitude 0..100, Geometry/Color Distortion/Rate/Sub Influence/Noise Strength/Quantity/Random Speed 0..100, Distortion Complexity 1..12, Scale X/Y/Z 10..400%, Translate X/Y/Z -100..100, Sub Scaling 25..800%, Noise Scale 10..800%, Distortion/Color/Noise Evolution -100..100, Noise Cycle Speed 0..100, FOV H 30..360, V 30..180.
- The documented "Quantity settings" noise cycle speed control is exposed as `noise_cycle_speed`.
- Cost per pixel: 4 `noise3` lookups, ~4 hash3 lookups, up to 4 bilinear source taps; closed-form, no passes/buffers, deterministic per frame. Fuel stays well under the 200M/frame budget.
- Output is premultiplied RGBA8 at source dimensions; in stereo layouts each eye is glitched independently using its own normalized eye UV and source half.
