# BCC Lens Blur Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_lens_blur_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC Lens Blur Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Clean-room lens-defocus transition that extracts and boosts specular highlights, blurs them with a shaped iris bokeh kernel and composites the result over an underlying dissolve. Source is outgoing; required `to` is incoming. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns nearest `to`. Both render passes guard on the same active range and write zeros at endpoints; the final shader returns immediately.
2. **Pass `lb_hi` (rgba32f).** Mixes source and `to` with the duration-timed dissolve `D`, converts luma to a highlight weight with `smoothstep(highlight_threshold, threshold+0.4*boost_soften+0.02, luma)`, modulates it with deterministic 3-octave FBM highlight noise and stores `mixed RGB * highlight_boost * highlight_weight * noise_mod` (alpha stores gain).
3. **Pass `lb_bokeh` (rgba32f).** Applies a bounded 19-tap nearest bokeh kernel to `lb_hi`: 1 center tap (weight 0.10), 6 inner taps at half the shaped iris radius (0.075 each) and 12 outer taps on the iris boundary (0.03 each), weights normalized. The iris radius uses `r(theta) = mix(1, cos(pi/N)/cos(sectorfold), curvature)` with `N = 32` effectively circular for `Circle` or `round(iris_sides)` for `3-16 Sides`, rotated by `iris_rotation`. `bokeh_shading` reduces outer/inner ring weights toward the center. Kernel radius grows with the transition hump.
4. **Final shader.** Computes the duration-timed base dissolve, a 5-tap nearest cross rack-focus blur (center 0.4 + 4 axial neighbors 0.15 each) at radius proportional to the hump, mixes base toward it by `0.65 * envelope`, then adds the blurred `lb_bokeh` highlights weighted by the hump using `Boost/Sup Mode`: `RGB Max` adds per-channel bokeh, `RGB Glow` adds 1.35x per-channel, `Luma Boost to White` adds 1.25x equal luma, `Luma` adds 0.9x half-luma/half-channel mix. `suppress_threshold` darkens dark base areas by up to 45% of the hump.
5. **Noise.** `noise_intensity` sets modulation depth, `noise_scale` and `noise_stretch` scale X/Y FBM coordinates, `noise_seed` seeds FBM, and `noise_blur` flattens noise contrast around 0.5.
6. **View Iris.** When enabled inside the active transition, the final shader outputs an opaque grayscale iris shape on black instead of the dissolve/effect.

### Clean-room approximations and limitations

- Official docs list 27 controls and four groups but publish no kernel, bokeh construction, defaults, ranges or mode formulas. The 19-tap geometry, polygon radial function, darkening constants, noise coordinates, mode formulas, hump curve and defaults/ranges are clean-room choices.
- A true lens diaphragm has continuous diffraction; here the bokeh is a fixed 19-tap nearest-sampled kernel and may show discrete tap structure on tiny bright points.
- Defocus is approximated by a 5-tap cross blur of the mixed dissolve plus the 19-tap blurred highlight layer, not by physically accurate per-layer circle-of-confusion convolution. `Noise Blur` reduces noise contrast rather than running another blur pass.
- `suppress_threshold` is interpreted as a dark-area attenuation strength rather than a full shadow-boost tone curve. `View Iris` is a diagnostic grayscale preview active only for completion strictly between 0 and 100; it is not a full HUD.
- HUD-only `View Ease Curve` and Continuum shared host controls are omitted. Defaults: Circle iris, `curvature` 65, `boost_sup_mode` `Luma Boost to White`, highlight boost 100, threshold 65, soften 25, noise 25/2/1/25/0.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `view_iris` | bool | false | true / false | Iris Group | Displays the simulated iris shape as a grayscale mask on black (active during the transition). |
| `iris_shape` | enum | Circle | Circle / 3-16 Sides | Iris Group | Highlight shape: circular or a regular polygon. |
| `iris_sides` | int | 6 | 3..16 | Iris Group | Number of polygon sides when Iris Shape is 3-16 Sides. |
| `curvature` | float | 65 | 0..100 percent | Iris Group | Curves polygon iris edges toward a circle; 100 makes the polygon circular. |
| `iris_rotation` | float | 0 | -180..180 degrees | Iris Group | Rotates the iris shape and its bokeh kernel. |
| `bokeh_shading` | float | 35 | 0..100 percent | Iris Group | Softens the bokeh highlight falloff toward the iris edge. |
| `noise_intensity` | float | 25 | 0..100 percent | Noise Group | Adds direct per-highlight texture noise modulation. |
| `noise_scale` | float | 2 | 0.25..8 x | Noise Group | Size of the highlight noise structure. |
| `noise_stretch` | float | 1 | 0.25..8 x | Noise Group | Stretches the highlight noise along X. |
| `noise_blur` | float | 25 | 0..100 percent | Noise Group | Smooths the generated highlight noise contrast. |
| `noise_seed` | float | 0 | 0..9999 | Noise Group | Deterministic seed for highlight noise. |
| `boost_sup_mode` | enum | Luma Boost to White | RGB Max / RGB Glow / Luma Boost to White / Luma | Highlights Group | How extracted highlights are composited back: per-channel max, RGB glow, luma boost toward white or plain luma. |
| `highlight_boost` | float | 100 | 0..400 percent | Highlights Group | Intensity of the defocused specular highlight boosting. |
| `highlight_threshold` | float | 65 | 0..100 percent | Highlights Group | Luma cut-off above which pixels enter the highlight/bokeh layer. |
| `suppress_threshold` | float | 0 | 0..100 percent | Highlights Group | Darkens shadows during the peak of the transition. |
| `boost_soften` | float | 25 | 0..100 percent | Highlights Group | Softens the highlight and shadow boosting transitions. |
| `damage_ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the defocus effect ramps in. |
| `damage_ease_mid` | float | 0 | 0..100 percent | The Animation Tuning Group | Shapes the rate of change in the middle of the transition. |
| `damage_ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the defocus effect settles out. |
| `dissolve_duration` | float | 100 | 0..100 percent | The Animation Tuning Group | Timing window of the underlying dissolve relative to the lens-blur animation. |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip, shot B), declared in `effect.inputs` with role `image`.
- Output `rgba8`, dimensions `same` as source; premultiplied RGBA with RGB clamped to output alpha. Nearest sampling (`filter 0`, clamp wrap).
- Exact 0/1 handling: `completion <= 0` copies source; `completion >= 100` returns nearest `to`.

## Presets

Six presets (`circle_clean`, `hex_bokeh`, `star_white`, `subtle_rack`, `view_iris`, `full`) cover circular, hexagonal, octagonal white, subtle Luma rack focus, the iris preview and the exact 100% endpoint.

| Preset | Description | Overrides |
| --- | --- | --- |
| `circle_clean` | Circular iris, subtle low-noise bokeh and clean RGB glow. | `completion`=50, `iris_shape`=Circle, `curvature`=100, `bokeh_shading`=25, `noise_intensity`=10, `boost_sup_mode`=RGB Glow, `highlight_boost`=110, `highlight_threshold`=60, `suppress_threshold`=10, `boost_soften`=30, `dissolve_duration`=90 |
| `hex_bokeh` | Six-sided iris with rotated polygon highlights and stronger noise. | `completion`=50, `iris_shape`=3-16 Sides, `iris_sides`=6, `curvature`=20, `iris_rotation`=15, `bokeh_shading`=55, `noise_intensity`=35, `boost_sup_mode`=RGB Max, `highlight_boost`=160, `highlight_threshold`=55, `suppress_threshold`=20 |
| `star_white` | Eight-sided iris with a white luma highlight boost and longer hold. | `completion`=50, `iris_shape`=3-16 Sides, `iris_sides`=8, `curvature`=10, `iris_rotation`=22.5, `noise_intensity`=20, `boost_sup_mode`=Luma Boost to White, `highlight_boost`=200, `highlight_threshold`=50, `damage_ease_mid`=20, `dissolve_duration`=80 |
| `subtle_rack` | Soft circular rack focus with low boost and no noise. | `completion`=50, `iris_shape`=Circle, `curvature`=100, `bokeh_shading`=20, `noise_intensity`=0, `boost_sup_mode`=Luma, `highlight_boost`=60, `highlight_threshold`=75, `suppress_threshold`=15, `dissolve_duration`=100 |
| `view_iris` | Diagnostic grayscale view of a nine-sided iris at midpoint. | `completion`=50, `view_iris`=true, `iris_shape`=3-16 Sides, `iris_sides`=9, `curvature`=25, `iris_rotation`=10 |
| `full` | Fully on to image. | `completion`=100 |

## Fuel and performance

Two rgba32f passes plus final shader (3 passes total, within the 8-pass limit). `lb_hi`: 8 nearest input channel reads plus 3-octave `fbm2` when noise intensity > 0. `lb_bokeh`: exactly 19 nearest pass taps x 3 channels (bounded; zero extra taps). Final: 5-position cross x 2 inputs x 4 channels = 40 nearest input channel reads, 3 bokeh pass reads, no loops. Endpoint guards skip all work. View Iris skips dissolve/bokeh math and only uses trigonometry.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_blur_dissolve' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_lens_blur_dissolve' --out 'D:\fx\ninocut-fx-test\wave9\bcc_lens_blur_dissolve\plugin.wasm' --no-package --json
```

MIT License.
