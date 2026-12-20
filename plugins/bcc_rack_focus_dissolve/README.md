# BCC Rack Focus Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rack_focus_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Rack Focus Dissolve** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

1. **Exact endpoints.** Completion (or Auto progress) at 0 copies the source; 100 returns the nearest `to` pixel before any blur, bokeh, grade or sampling work.
2. **Eased progress & envelope.** Ease In/Out blend progress with `p^2` and `1-(1-p)^2`. The bell envelope `4u(1-u)` is raised to `mix(1, 0.45, ease_mid)` to shape the middle of the rack focus. The dissolve uses the eased progress `u`.
3. **Rack Focus Group.** Defocus peak radius in pixels is `blur_x * 0.0032 * min(width,height) * env` horizontally and `blur_y * ...` vertically (Blur Y follows Blur X when Blur Gang is on), so defocus is zero at the endpoints and strongest mid-transition.
4. **Aperture bokeh.** Each clip is gathered with 9 nearest taps: a centre tap (weight 0.25) plus an 8-tap elliptical ring (weight 0.09375 each). Ring tap angles are rotated by Angle and shaped by a Facets-sided polygon radius `cos(pi/N)/cos(sector)` blended toward a circle by Curvature. The centre-weighted sum is the defocused base; highlight energy is the same gather weighted by the smoothstep luminance matte window from Matte Position and Range.
5. **Bokeh blend.** Highlight gather is mixed with the blurred highlight base by Blur, tinted by Color, multiplied by Brightness and the bell envelope, then combined over each defocused clip using Add or Screen.
6. **Dissolve & grade.** The two rack-focused clips and their alphas are mixed by eased progress, then straight colour passes through the Color Correct group (temperature, cyan/magenta, RGB gains, saturation, hue rotation, brightness, contrast, gamma). Output is premultiplied and clipped to alpha.

**Color Correct group.** Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green and Blue are applied to the active transition image (borders in the wipes are composited afterwards and stay ungraded).

### Clean-room approximations and limitations

- Documentation lists 28 controls in 5 groups without defaults, ranges, formulas or presets; defaults, bounds, tap weights and the bell/defocus model are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering) and Continuum shared host controls (Mix with Original, Preserve Alpha, Mocha, Compare Mode) are omitted.
- The defocus is a bounded 9-tap aperture gather per clip (nearest sampling) rather than a true lens simulation; alpha is dissolved but not blurred, so transparent edges do not bleed.
- Matte Position maps to a luminance window midpoint that shifts from shadows (0) to highlights (100); Range widens the window symmetrically around the mapped midpoint.
- Auto animation uses NinoCut sequence length (duration x fps).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
| `blur_x` | float | 24 | 0..100 | Rack Focus Group |
| `blur_y` | float | 24 | 0..100 | Rack Focus Group |
| `blur_gang` | bool | true | true / false | Rack Focus Group |
| `bokeh_blend` | enum | Screen | Add, Screen | Aperature Group |
| `bokeh_brightness` | float | 140 | 0..400 | Aperature Group |
| `bokeh_facets` | int | 6 | 3..12 | Aperature Group |
| `bokeh_curvature` | float | 80 | 0..100 | Aperature Group |
| `bokeh_angle` | float | 0 | -180..180 | Aperature Group |
| `bokeh_color` | color | #ffffff | color | Aperature Group |
| `bokeh_blur` | float | 25 | 0..100 | Aperature Group |
| `matte_position` | float | 78 | 0..100 | Matte Group |
| `matte_range` | float | 35 | 0..100 | Matte Group |
| `hue` | float | 0 | -180..180 | Color Correct |
| `saturation` | float | 100 | 0..400 | Color Correct |
| `brightness` | float | 0 | -100..100 | Color Correct |
| `contrast` | float | 100 | 0..400 | Color Correct |
| `gamma` | float | 1 | 0.1..4 | Color Correct |
| `temperature` | float | 0 | -100..100 | Color Correct |
| `cyan_magenta` | float | 0 | -100..100 | Color Correct |
| `red` | float | 100 | 0..400 | Color Correct |
| `green` | float | 100 | 0..400 | Color Correct |
| `blue` | float | 100 | 0..400 | Color Correct |
| `ease_in` | float | 0 | 0..100 | Animation Tuning Group |
| `ease_mid` | float | 35 | 0..100 | Animation Tuning Group |
| `ease_out` | float | 0 | 0..100 | Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip), role `image`.
- Output `rgba8`, dimensions `same`; nearest sampling only.

## Presets

7 presets:

- **`start`** - 0%: source only.
- **`half_rack`** - 50% default hexagonal rack-focus dissolve with white bokeh.
- **`anamorphic_bokeh`** - 50% tall oval bokeh with strong horizontal blur, warm tint and Add blend.
- **`soft_defocus`** - 60% gentle round defocus with reduced bokeh brightness.
- **`warm_grade`** - 50% defocus with a warm, contrasty Color Correct finish.
- **`cool_cinema`** - 50% rounded octagonal bokeh with a cool teal grade.
- **`full`** - 100%: to image only.

## Fuel and performance

Single pass, no buffers or named passes, no while loops. Active pixels run two fixed 8-iteration loops (one per clip) of nearest channel taps: 2 centre taps + 16 ring taps = 18 sampled coordinates (72 channel reads), skipped when both radii are near zero. The grade, aperture polygon and matte math are closed-form. Endpoints skip all work. Deterministic, non-temporal, comfortably inside the host budget of 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rack_focus_dissolve' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rack_focus_dissolve' --out 'D:\fx\ninocut-fx-test\wave18\bcc_rack_focus_dissolve\plugin.wasm' --no-package --json
```

MIT License.
