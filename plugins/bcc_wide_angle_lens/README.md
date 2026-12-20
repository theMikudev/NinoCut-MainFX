# BCC+ Wide Angle Lens

NinoCut MainFX effect `com.themikudev.mainfx.bcc_wide_angle_lens` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Wide Angle Lens** (BCC Lens category), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The public documentation describes BCC+ Wide Angle Lens as rapidly mimicking a wide-angle lens by introducing controlled distortion that exaggerates perspective, adds edge stretch or creates an ultra-wide feel. Documented controls: **Distortion** (pulls the corners of the image outward), **X and Y Correction** (compensate for the deformation introduced by Distortion and refine the overall shape), **Edge Mode** (Transparent, Repeat default, Reflect, Wrap) and **GPU Rendering**. No formulas, ranges or defaults are published apart from Repeat being the default edge mode. **Note: the research table names only "X and Y Correction" while the per-category control list split it into separate X and Y controls; this clean-room build exposes them as `x_correction` and `y_correction`.**

### Clean-room model

Each output pixel is inverse-mapped to one source coordinate and sampled with **nearest filtering** (four scalar RGBA fetches, one spatial tap):

1. **Normalized space**: output pixel `(x,y)` is offset from the fixed frame centre `(width/2, height/2)` and divided by the half-diagonal `R = hypot(width,height)/2` -> `(ux, uy)`.
2. **X/Y Correction**: `sx = max(1 + x_correction/100, 0.05)`, `sy = max(1 + y_correction/100, 0.05)`; sampling coordinates become `vx = ux/sx`, `vy = uy/sy`. Positive X widens the image horizontally, positive Y stretches it vertically, and both alter the radial field so the overall shape can be refined after distortion.
3. **Distortion**: radial factor `f = 1 / max(1 + (distortion*0.005) * (vx^2 + vy^2), 0.12)`. For positive Distortion, `f < 1`: corners sample closer to the centre and are pulled outward, stretching the edges for the wide-angle look.
4. **Back to pixels**: `px = width/2 + vx*f*R`, `py = height/2 + vy*f*R`.
5. **Edge Mode**: samples inside the source frame are clamped and fetched nearest. Samples outside go through the selected mode: **Transparent** -> RGBA 0; **Repeat** (default) -> clamp/extend edge pixels; **Reflect** -> mirror with period `2*(size-1)`; **Wrap** -> floor modulo `size`.

**Neutral early-out**: when Distortion, X Correction and Y Correction are all zero, no sampling occurs and channels stay untouched.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Clean-room approximations and limits

- Distortion is the single-term reciprocal radial law `1/(1 + k*r^2)` with scale 0.005 and lower clamp 0.12; there is no true 3D camera/focal-length model, no perspective re-projection and no lens-profile database.
- X and Y Correction are modeled as independent horizontal/vertical scales of the sampling grid; they are clean-room shape refinements, not a vendor homography.
- Nearest sampling keeps fuel low; strong remaps can show stair-stepping on fine lines. Transparent mode clears colour and alpha outside the mapped frame; the other modes keep alpha from the mapped source pixel.
- Ranges (Distortion limited to 0..100), defaults (other than Repeat), formulas and presets are clean-room choices, not vendor values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| distortion | float | 0 | 0..100 % | Pulls corners outward (samples closer to centre). |
| x_correction | float | 0 | -100..100 % | Horizontal shape refinement / widening. |
| y_correction | float | 0 | -100..100 % | Vertical shape refinement / stretching. |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect, Wrap | Handling of samples mapped outside the frame. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| wide_28mm | Gentle wide-angle feel. | distortion 22 |
| wide_21mm | Noticeable wide-angle look. | distortion 38 |
| ultra_wide_16mm | Strong ultra-wide look. | distortion 58 |
| fisheye_10mm | Extreme fisheye-style stretch. | distortion 82 |
| wide_refined | Distortion plus slight X/Y refinement. | distortion 45, x_correction 6, y_correction 4 |
| anamorphic_wide_refine | Horizontal widening, slight vertical tightening. | distortion 50, x_correction 12, y_correction -6 |
| wide_transparent_edges | Transparent uncovered borders. | distortion 35, edge_mode Transparent |
| wide_reflect_edges | Mirrored edges. | distortion 48, edge_mode Reflect |
| wide_wrap_creative | Tiled edges. | distortion 60, edge_mode Wrap |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). Identity settings are a zero-tap early-out. Active in-frame pixels perform closed-form arithmetic and exactly one nearest RGBA source tap (4 scalar fetches); Transparent out-of-frame pixels skip sampling. No loops, passes, buffers or extra inputs. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
