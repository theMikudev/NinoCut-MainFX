# BCC+ Radial Exposure

NinoCut MainFX effect `com.themikudev.mainfx.bcc_radial_exposure` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Radial Exposure** (BCC Lens category), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The public documentation describes BCC+ Radial Exposure as brightening and/or darkening the centre or edges of an image, commonly used to correct lens vignetting or emphasize a subject. The only documented control is **View** with **Output**, **Spot** (shows the spot gradient), **Edges** (lightens or darkens edges) and **Center** (lightens or darkens centre). No formula, ranges or defaults for the light controls are published.

### Clean-room model

The shader performs **zero source lookups**: it only scales the working RGBA8 channels (premultiplied), so alpha and transparent regions are preserved naturally.

1. **Spot geometry**: around `Center * (width,height)`, offset `(x - cx, y - cy)` is rotated clockwise by Rotation, the rotated X offset is divided by Aspect, and the distance `d = hypot(rx/aspect, ry)` is measured against the frame half-diagonal `H = hypot(width,height)/2`.
2. **Spot weight**: inner radius `r0 = Size/100 * H`; outer radius `r0 + Falloff/100 * H`. Inside `r0`, weight `w = 1`; it falls smoothly to 0 at the outer radius via `w = 1 - smoothstep(r0, outer, d)`. Falloff 0 gives a hard step.
3. **Lights in stops**: Center Light `cl` and Edges Light `el` (-4..4 stops default 0). Total gain `2^(cl*w + el*(1-w))`: the centre exposes with weight `w`, the edges with weight `1 - w`.
4. **Output**: channels are multiplied by the gain and clamped to 0..1, then blended with the untouched source by **Mix With Original** (premultiplied RGBA).
5. **Views**: `Spot` outputs grayscale `(w,w,w)` with alpha 1. `Edges` outputs the image scaled only by `2^(el*(1-w))`. `Center` outputs the image scaled only by `2^(cl*w)`. Mix With Original is not applied to these stage views.

**Neutral early-out**: in Output view when Center Light and Edges Light are both 0, or Mix With Original is 0, the shader does nothing and channels stay untouched.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Clean-room approximations and limits

- Only View is documented by Boris FX; Center Light, Edges Light, Center, Size, Falloff, Aspect, Rotation and Mix With Original are clean-room controls modeled on the documented lighten/darken-center-or-edges behavior and the shared BCC+ gradient-style layout.
- Exposure is a linear light multiply in the working colour space (no linearization, no highlight roll-off beyond the RGBA8 clamp, no colour tint on the light).
- Output, Edges and Center operate on premultiplied RGBA8 channels, so semi-transparent pixels scale with the same gain; Spot view forces alpha 1.
- Presets and numeric ranges are clean-room starting points, not vendor values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Spot, Edges, Center | Combined result, spot gradient, edges-only stage, center-only stage. |
| center_light | float | 0 | -4..4 stops | Exposure for the centre of the spot (negative darkens). |
| edges_light | float | 0 | -4..4 stops | Exposure for the edges outside the spot (positive brightens). |
| center | vec2 | [0.5, 0.5] | normalized, clamped -2..3 | Spot centre. |
| size | float | 50 | 1..200 % of half-diagonal | Radius of the fully lit centre. |
| falloff | float | 50 | 0..100 % of half-diagonal | Width of the smooth fade outside Size. |
| aspect | float | 1 | 0.05..20 | Horizontal elongation of the ellipse. |
| rotation | float | 0 | -180..180 deg | Clockwise ellipse rotation around Center. |
| mix_with_original | float | 100 | 0..100 % | Blend adjusted Output with source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| vignette_correct | Mild lens vignette correction. | edges_light 1.0, size 45, falloff 70 |
| vignette_correct_strong | Stronger vignette correction. | edges_light 1.8, center_light 0.1, size 40, falloff 85 |
| edge_darken | Classic dark vignette. | edges_light -1.6, size 50, falloff 65 |
| center_spotlight | Bright centre, dark edges. | center_light 1.2, edges_light -1.8, size 35, falloff 55 |
| center_glow | Soft centre/edge lift. | center_light 0.9, edges_light 0.25, size 55, falloff 80 |
| soft_ellipse_light | Rotated elliptical centre lift. | center_light 0.8, edges_light -0.8, aspect 1.8, rotation -25 |
| matte_spot_view | Spot gradient matte. | view Spot |
| edges_only_brighten | Edge-only lift. | edges_light 0.9, size 55, falloff 50 |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). The shader performs **zero source taps** in every mode: it only evaluates closed-form geometry, `exp2` and channel scaling. Neutral Output settings skip even the geometry and leave channels untouched. No loops, passes, buffers or extra inputs. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
