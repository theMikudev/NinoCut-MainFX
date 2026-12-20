# BCC+ Chromatic Aberration

NinoCut MainFX effect `com.themikudev.mainfx.bcc_chromatic_aberration` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Chromatic Aberration** (BCC Lens category), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The public documentation describes a lens filter that reproduces chromatic aberration by distorting the red/cyan, green/magenta and blue/yellow channel pairs independently, with controls **Red/Cyan**, **Green/Magenta**, **Blue/Yellow**, **Distortion** (negative pulls corners inward, positive pushes corners outward), **Anamorphic Squeeze**, **Curvature X and Curvature Y**, **Center X and Center Y** and **GPU Rendering**. No formulas, ranges or defaults are published.

### Clean-room model

Each of the three output channels is sampled independently with **nearest filtering** (one scalar fetch per channel, at most three taps per pixel):

1. **Normalized offset**: output pixel `(x,y)` is offset from `Center * (width,height)` and divided by the half-diagonal `R = hypot(width,height)/2`.
2. **Pair strengths**: the three pair controls mix so that each pair pushes its primary channel opposite to the other two:
   `kR = (red_cyan - 0.5*(green_magenta + blue_yellow)) * 0.004`,
   `kG = (green_magenta - 0.5*(red_cyan + blue_yellow)) * 0.004`,
   `kB = (blue_yellow - 0.5*(red_cyan + green_magenta)) * 0.004`.
   Setting all three pairs equal therefore produces no net chromatic split.
3. **Anamorphic squeeze**: radial metric weights `ax = u*(1 + 0.35*s)`, `ay = v*(1 - 0.35*s)` with `s = anamorphic_squeeze/100`, giving an elliptical distortion field for anamorphic footage without moving the centre.
4. **Radial distortion**: each channel factor is `1 / max(1 + k*r2, 0.2)`, where `r2 = ax^2 + ay^2`. Positive strength samples closer to the centre, pushing that channel's corners outward; negative strength pulls them inward.
5. **Curvature X/Y**: shared odd quadratic bends `kx*u*|u|` and `ky*v*|v|` (`kx = curvature_x*0.004`, `ky = curvature_y*0.004`) add non-radial horizontal/vertical asymmetry.
6. **Sampling**: channel coordinates are clamped to the source frame and fetched nearest; alpha is the untouched source alpha when Preserve Alpha is on, otherwise alpha from the green tap. **Mix With Original** blends processed and source values (premultiplied RGBA).

**Neutral early-out**: when all six distortion/curvature controls are zero, or Mix With Original is 0, no sampling is performed and the source passes through untouched. When Preserve Alpha is on, alpha costs no extra lookup.

`gpu_rendering` is accepted for control parity only; every option runs the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Clean-room approximations and limits

- Radial distortion is the single-term reciprocal `1/(1 + k*r2)` (clamped at 0.2) with strength scale 0.004; there is no per-group tab UI, no vendor look-up table and no real anamorphic lens model.
- Curvature X/Y are odd quadratic `u*|u|` bends shared by all channels; they are clean-room approximations of the documented "non-radial asymmetric distortions".
- Nearest sampling keeps fuel low; fine lines under strong separation can stair-step. Frames are clamped at the border (no wrap/reflect mode is documented for this filter).
- Range/default/unit values, pair-mixing algebra and presets are clean-room choices, not vendor values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| red_cyan | float | 0 | -100..100 % | Red/Cyan pair distortion. |
| green_magenta | float | 0 | -100..100 % | Green/Magenta pair distortion. |
| blue_yellow | float | 0 | -100..100 % | Blue/Yellow pair distortion. |
| anamorphic_squeeze | float | 0 | -100..100 % | Elliptical weighting of the radial metric. |
| curvature_x | float | 0 | -100..100 % | Shared horizontal odd-quadratic bend. |
| curvature_y | float | 0 | -100..100 % | Shared vertical odd-quadratic bend. |
| center | vec2 | [0.5, 0.5] | normalized, clamped -1..2 | Optical centre. |
| preserve_alpha | bool | true | true / false | Keep untouched source alpha (off: alpha from green tap). |
| mix_with_original | float | 100 | 0..100 % | Blend processed result with source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| subtle_fringes | Light lateral fringing. | red_cyan 18, blue_yellow -14 |
| red_blue_split | Strong red/blue split. | red_cyan 55, blue_yellow -45 |
| green_magenta_pop | Green vs magenta separation. | green_magenta 45, red_cyan 12, blue_yellow 20 |
| anamorphic_squeeze_fix | Elliptical metric plus mild split. | anamorphic_squeeze 35, red_cyan 25, blue_yellow -20 |
| vintage_curved_corners | Axis curvature with warm corner fringes. | curvature_x 25, curvature_y -15, red_cyan 30, blue_yellow -25 |
| correct_lateral_ca | Opposite-sign geometry to cancel lateral CA. | red_cyan -22, green_magenta 10, blue_yellow 16 |
| wide_corner_fringe | Heavy corner fringing. | red_cyan 70, blue_yellow -60 |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). The identity path is a zero-tap early-out. Active pixels do closed-form arithmetic and at most three nearest scalar source fetches (R, G, B taps; alpha is reused or fetched from the green tap), with no loops, passes, buffers or extra inputs. Build validation uses SDK 1.8.0 `Build.exe --check` / build.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
