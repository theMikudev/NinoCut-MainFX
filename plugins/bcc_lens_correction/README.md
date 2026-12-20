# BCC Lens Correction

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_correction` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Lens Correction** (catalog `fx-bcc-bcc-image-restoration-bcc-lens-correction`, category BCC Image Restoration), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The docs describe BCC Lens Correction as reducing/removing distortion from wide-angle and fisheye lenses and performing simple perspective corrections, including GoPro-specific presets. Nine controls are documented: **Correction** (positive for barrel/wide-angle/fisheye, negative for pincushion), **Scale Master**, **Scale X**, **Scale Y**, **Rotation**, **Vertical Perspective**, **Horizontal Perspective**, **Pan** and **Lens Center**. No formulas, ranges or defaults are published.

### Clean-room model

Each output pixel is inverse-mapped to one source coordinate; the source is sampled once with **nearest filtering** (4 scalar RGBA lookups, wrapped as one sample lookup). Samples outside the source frame produce transparent black. Alpha comes from that single lookup.

1. **Normalized space**: output pixel `(x,y)` is centered on the frame center `(width/2, height/2)`, divided by half-diagonal `R = hypot(width,height)/2`, so corners are about radius 1.
2. **Pan**: subtract `Pan * (width,height)` before sampling, so positive X/Y move content right/down.
3. **Zoom**: divide coordinates by `ScaleMaster/100 * ScaleX/100` horizontally and `ScaleMaster/100 * ScaleY/100` vertically; larger scales zoom in (sample closer to center) and expose fewer uncovered borders.
4. **Perspective**: projective pinch `u' = u / d, v' = v / d` with `d = max(1 + vp*v + hp*u, 0.2)`, where `vp = Vertical Perspective/100`, `hp = Horizontal Perspective/100`. Positive vertical perspective compresses the top and expands the bottom; positive horizontal perspective compresses the left and expands the right.
5. **Rotation** around frame center; positive angles rotate the image clockwise on screen.
6. **Radial lens distortion** around Lens Center `C = LensCenter * (width,height)` (default [0.5,0.5]): with lens-centered normalized radius `r`, source radius is `r_s = r * (1 - k*r^2)`, `k = Correction/100 * 0.85`, factor clamped to at least 0.08. Positive Correction samples inward toward the lens center (stretches edges outward) and removes barrel/fisheye distortion; negative Correction samples outward and removes pincushion distortion.
7. **Frame test**: if the source coordinate is within `[-0.5, width-0.5] x [-0.5, height-0.5]`, output is the nearest clamped-edge lookup; otherwise RGBA = 0 (transparent).

**Neutral early-out**: when Correction, Rotation, Perspective and Pan are zero and Scale Master, Scale X and Scale Y are 100, channels stay untouched with no sampling (Lens Center alone does nothing at identity).

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Clean-room approximations and limits

- Radial distortion is the single-term polynomial `r*(1 - k*r^2)` limited to 0.85*Correction/100; there is no higher-order or lens-profile database. The docs list GoPro presets without values, so GoPro-style presets are clean-room starting points.
- Perspective uses a single projective denominator rather than a full 3x3 homography/corner-pin solve; Pan and Lens Center ranges/defaults are clean-room choices.
- Nearest sampling is used instead of bilinear/Catmull-Rom to keep fuel low; straight lines can show stair-stepping after strong remaps. Outside-frame regions become transparent rather than clamped edges, so Scale Master can be used to recover a filled frame.
- No extra inputs, passes, loops or temporal state.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| correction | float | 0 | -100..100 % | Positive corrects barrel/fisheye, negative corrects pincushion. |
| lens_center | vec2 | [0.5, 0.5] | normalized, clamped -1..2 | Optical center for radial distortion. |
| scale_master | float | 100 | 10..300 % | Uniform zoom after distortion (higher zooms in). |
| scale_x | float | 100 | 10..200 % | Horizontal scale factor. |
| scale_y | float | 100 | 10..200 % | Vertical scale factor. |
| rotation | float | 0 | -180..180 deg | Clockwise-positive rotation around frame center. |
| vertical_perspective | float | 0 | -100..100 % | Projective vertical keystone. |
| horizontal_perspective | float | 0 | -100..100 % | Projective horizontal keystone. |
| pan | vec2 | [0, 0] | normalized, clamped -2..2 | Framing translation (positive moves content right/down). |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| gopro_wide | Moderate wide-angle barrel correction. | correction 45, scale_master 112 |
| gopro_superview | Stronger Superview-style correction. | correction 70, scale_master 126, scale_x/y 96 |
| fisheye_strong | Heavy barrel/fisheye correction. | correction 90, scale_master 140 |
| pincushion_correct | Pincushion correction. | correction -40, scale_master 106 |
| keystone_vertical | Vertical perspective correction. | vertical_perspective 30, scale_master 112 |
| architectural_horizontal | Horizontal perspective correction. | horizontal_perspective -28, scale_master 110 |
| rotate_and_reframe | Clockwise rotation plus pan/zoom. | rotation 5, pan [0.06,-0.03], scale_master 112 |
| off_center_lens | Off-center optical axis. | lens_center [0.46,0.52], correction 32, scale_master 110 |
| subtle_wide | Light barrel correction. | correction 25, scale_master 105 |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). The identity path is a zero-tap early-out. Active pixels evaluate closed-form trig/projective/radial math and exactly one nearest RGBA source lookup (4 scalar fetches), with no loops, passes, buffers or extra inputs. Outside-frame pixels skip the lookup. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
