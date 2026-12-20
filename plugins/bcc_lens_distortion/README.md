# BCC+ Lens Distortion

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_distortion` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Lens Distortion** (BCC Lens category), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The public documentation describes BCC+ Lens Distortion as correcting barrel and pincushion distortion from camera lenses and creatively mimicking wide-angle lenses. Documented controls: **Distortion** (negative pulls corners outward, useful for correcting barrel; positive pulls corners inward, useful for correcting pincushion), **Anamorphic Squeeze**, **Curvature X / Curvature Y**, **Center**, **Edge Mode** (Transparent, Repeat default, Reflect, Wrap) and **GPU Rendering**. No formulas, ranges or defaults are published apart from Repeat being the default edge mode.

### Clean-room model

Each output pixel is inverse-mapped to one source coordinate and sampled with **nearest filtering** (four scalar RGBA fetches, one spatial tap):

1. **Normalized space**: output pixel `(x,y)` is offset from `Center * (width,height)` and divided by the half-diagonal `R = hypot(width,height)/2` -> `(ux, uy)`.
2. **Anamorphic Squeeze**: horizontal scale `a = max(1 + anamorphic_squeeze/100, 0.25)`; sampling coordinates become `u = ux / a`, `v = uy`. Positive values widen the image horizontally (desqueeze); negative values compress it.
3. **Distortion**: radial factor `f = max(1 + (distortion*0.005) * (u^2 + v^2), 0.12)`. Negative distortion gives `f < 1`: the corner samples closer to centre, so content is pulled outward (corrects barrel). Positive distortion gives `f > 1`: corners sample further out and are pulled inward (corrects pincushion).
4. **Curvature X/Y**: shared non-radial odd-quadratic bends add `kx*u*|u|` and `ky*v*|v|` (`kx = curvature_x*0.004`, `ky = curvature_y*0.004`).
5. **Back to pixels**: `px = Center.x*width + (u*f + kx*u*|u|) * R`, `py = Center.y*height + (v*f + ky*v*|v|) * R`.
6. **Edge Mode**: samples inside the source frame are clamped and fetched nearest. Samples outside go through the selected mode: **Transparent** -> RGBA 0; **Repeat** (default) -> clamp/extend edge pixels; **Reflect** -> mirror with period `2*(size-1)`; **Wrap** -> floor modulo `size`.

**Neutral early-out**: when Distortion, Anamorphic Squeeze, Curvature X and Curvature Y are all zero, no sampling occurs and channels stay untouched (Center alone does nothing).

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Clean-room approximations and limits

- Single-term polynomial radial law `r*(1 + k*r^2)` with scale 0.005 and lower clamp 0.12; no higher-order or lens-profile database.
- Anamorphic Squeeze is modeled as a horizontal desqueeze factor that also normalizes the radial field, so squeeze alone scales the image horizontally rather than doing nothing.
- Curvature X/Y are odd quadratic `u*|u|` bends, a clean-room stand-in for asymmetric anamorphic distortion.
- Nearest sampling keeps fuel low; strong remaps can show stair-stepping on fine lines. Transparent mode clears both colour and alpha outside the mapped frame; the other modes keep alpha from the mapped source pixel.
- Ranges, defaults (other than Repeat), formulas and presets are clean-room choices, not vendor values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| distortion | float | 0 | -100..100 % | Negative corrects barrel (corners outward), positive corrects pincushion (corners inward). |
| anamorphic_squeeze | float | 0 | -100..100 % | Horizontal desqueeze scale `a = 1 + value/100` and elliptical radial field. |
| curvature_x | float | 0 | -100..100 % | Horizontal odd-quadratic bend. |
| curvature_y | float | 0 | -100..100 % | Vertical odd-quadratic bend. |
| center | vec2 | [0.5, 0.5] | normalized, clamped -1..2 | Distortion centre. |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect, Wrap | Handling of samples mapped outside the frame. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| wide_barrel_fix | Moderate barrel correction. | distortion -40 |
| strong_barrel_fix | Strong barrel correction. | distortion -72 |
| fisheye_barrel_fix | Heavy fisheye-style correction. | distortion -95 |
| pincushion_fix | Pincushion correction. | distortion 42 |
| anamorphic_desqueeze_2x | 2x horizontal desqueeze + light barrel fix. | distortion -22, anamorphic_squeeze 100 |
| anamorphic_desqueeze_133 | 1.33x desqueeze + light barrel fix. | distortion -15, anamorphic_squeeze 33 |
| asymmetric_curvature | Non-radial X/Y curvature. | curvature_x 35, curvature_y -20, distortion -15 |
| offcenter_barrel_fix | Off-center optical axis. | center [0.44,0.54], distortion -35 |
| creative_barrel_wrap | Inward pull with tiled edges. | distortion 55, edge_mode Wrap |
| transparent_pincushion_fix | Pincushion fix with transparent borders. | distortion 38, edge_mode Transparent |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). Identity settings are a zero-tap early-out. Active in-frame pixels perform closed-form arithmetic and exactly one nearest RGBA source tap (4 scalar fetches); Transparent out-of-frame pixels skip sampling. No loops, passes, buffers or extra inputs. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
