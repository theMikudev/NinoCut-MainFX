# ChromaTown

NinoCut MainFX effect `com.themikudev.mainfx.universe_chromatown` - clean-room remake of Maxon / Red Giant **Universe - ChromaTown** (Universe | Stylize, catalog `fx-rg-universe-chromatown`). Output: source-sized premultiplied `rgba8`.

Written only from the public documentation notes in `research/parts/redgiant_u04.md` and the Maxon help page `Stylize_chromatown.md`. No Red Giant code, binaries or presets were used. The docs describe the controls and qualitative behavior but publish no formulas, numeric ranges/defaults or preset looks; every formula, default, range and preset here is an explicit clean-room choice.

## Behavior

### Trajectory accumulation
The effect builds pseudo light rays by accumulating source samples along a trajectory `t` between two transforms, **Start** (`t = 0`) and **End** (`t = 1`). The number of taps is `steps = clamp(round(4 + quality*0.1), 4, 12)` (Quality 30 -> 7 taps, 90 -> 12 taps), placed at `ft = (k + 0.5)/steps`.

- **Completeness window.** `t0 = completeness_center/100`, `t1 = t0 + completeness/100`. With Completeness Capped on, both clamp to 0..1; with it off the transforms extrapolate before Start or beyond End. The trajectory parameter is `t = mix(t0, t1, ft)`.
- **Transform at t.** All per-end controls interpolate linearly in t: control point `P(t)`, scale `Sx,Sy` (Uniform scale uses one value for both axes; non-uniform uses Scale X/Y), rotation, lens distortion and blur. For output pixel `(x+0.5, y+0.5)`, the offset from `P(t)` is radially warped by `f = clamp(1 - lens*0.35*r2, 0.1, 4)` where `r2` is the normalized radius squared (positive values sample nearer the center = convex-lens appearance, negative = concave), rotated by `-rotation`, divided by scale, and added to the image center. Blur adds a radial offset along the offset direction of `(ft - 0.5) * 2 * blur_px` (blur px = blur*0.12), giving a soft sweep at each end.
- **Sampling.** Bilinear filtering, wrap = repeat when Repeat Edges is on, clamp otherwise. Samples outside 0..1 alpha contribute nothing.
- **Falloff weights.** None: 1. Smooth In: `smoothstep(0,1,t_clamped)` (stronger near End). Smooth Out: `1 - smoothstep` (stronger near Start). Smooth In/Out: `4*u*(1-u)` peaked mid-trajectory. When Falloff is not None the weight is raised to `gamma/50` (Falloff Gamma 0 -> exponent 0 -> no falloff/uniform, 50 -> neutral, 100 -> squared).

### Coloring
Straight source samples are optionally decoded to linear light with gamma 2.2 when Linear Gamma is on.

- **Chromatic Spectrum** (index 0): hue runs along the trajectory `h = fract(t*0.92 + 0.02)`, converted from HSV(h, 1, 1); saturation multiplier `sat = clamp(1 + (chroma_tint/100)*(1 - 2t), 0, 1)` is blended from white (no tint) to the spectrum color, then multiplied onto the sample. Chroma Tint 0 = fully saturated range; -100 = start desaturated / end saturated; +100 = the reverse.
- **Start/End Colorize** (1): Start and End colors are first desaturated by Color Amount (`mix(gray, color, amount/100)`), then gradient color at t is computed with RGB mix or CIELAB (D65) interpolation. The sample is multiplied by the gradient color.
- **Start/End Fill** (2): same gradient color, filling with solid color modulated by source luminance (`0.15 + 0.85*luma`).
- **Color Normalization**: for Colorize/Fill, mixes the colorized sample toward the original untinted sample.
- **Swap Start/End** swaps the Start/End colors and color amounts.

### Output
Accumulated straight color = weighted color sum / weighted alpha sum; coverage = weighted alpha sum / weight sum. Colorfulness scales saturation around Rec.709 luma; Linear Gamma re-encodes with gamma 1/2.2. Effect alpha = `coverage * alpha/100`.

**Composite Original**: None (effect only), Screen (`F + S - F*S`), Add (clamped sum), Behind (`F*(1 - Sa) + S`), In Front (`F + S*(1 - Fa)`), all in premultiplied space with combined alpha.

**Draw Overlay** draws the Start and End guides visibly: a ring (radius = max(8 px, 2.5% of min dimension), 1.5 px stroke), a center dot and a crosshair, in Start Color / End Color, with End drawn first and Start on top. Default Colors are #ff4d4d and #4d7dff; because Color Amount 0 would make guides gray, guides use the amount-adjusted Start/End colors.

## Parameters

37 parameters across Style / Trajectory / Chromatic Spectrum / Start/End Color / Start / End / Coloring / Output: `chroma_style`, `falloff`, `falloff_gamma`, `completeness`, `completeness_center`, `completeness_capped`, `quality`, `chroma_tint`, `color_interp`, `color_normalization`, `swap_start_end`, `start_color`, `start_color_amount`, `start_position`, `uniform_start_scale`, `start_scale`, `start_scale_x`, `start_scale_y`, `start_rotation`, `start_lens_distortion`, `start_blur`, `end_color`, `end_color_amount`, `end_position`, `uniform_end_scale`, `end_scale`, `end_scale_x`, `end_scale_y`, `end_rotation`, `end_lens_distortion`, `end_blur`, `colorfulness`, `alpha`, `repeat_edges`, `linear_gamma`, `composite_original`, `draw_overlay`. See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`spectrum_rays`, `chromatic_bloom`, `dual_colorize`, `solid_fill_echo`, `twisted_ribbon`, `partial_echo_in_front`, `rainbow_streak_screen`.

## Clean-room approximations and limits

- Documented: every control name and its qualitative meaning, Quality default 30 with banding at low values, Start/End examples (20% to 200% scale, -35 and 75 degree rotations, positions in opposite corners), Completeness 30 vs 100, Completeness Center 35 and 100, Chroma Tint -100/0/100 behavior, Color Normalization 0/100, RGB vs LAB interpolation, Falloff None vs Smooth In/Out, Composite Original options, and that Draw Overlay guides appear in the render. No formulas, numeric defaults/ranges, falloff option list beyond None/Smooth In/Out, light-ray algorithm, or preset names are published.
- Light rays are modeled as trajectory accumulation of transformed copies (zoom/rotate/translate/warp sweep). The real ChromaTown ray/subdivision algorithm is undocumented; this is the clean-room interpretation.
- Quality maps to 7..12 bilinear taps (max 12) to keep fuel bounded; official Quality examples (15/40/90) would suggest a much larger tap count. Banding is reduced by more taps, not by dithering.
- Lens Distortion uses a radial cubic-like multiplier clamped to 0.1..4; Blur is a radial sweep along the pixel-to-control-point direction, not a true 2D blur of each stage.
- Start/End Blur interpolates linearly by pixel spread (0..12 px at 100).
- Chromatic Spectrum hue mapping (fract(t*0.92+0.02)) and the 0.15+0.85*luma Fill modulation are original choices.
- Repeat Edges uses SDK wrap=1 (repeat); when off, wrap=0 (clamp).
- Per-pixel early behavior: the composite path for Composite Original None with alpha 100 outputs the effect layer only; for opaque footage Screen/Add/Behind/In Front mix in the source pixel at (x,y) unmodified.
- No extra image inputs, buffers, passes or persistent state.

## Performance and fuel

Single pass. Per pixel: `steps` iterations (4..12) x 4 bilinear source reads (16 memory taps per iteration, 64..192 taps worst case) plus noise-free transform math. The accumulation loop is fixed by the Quality parameter which is constant for the whole render. CIELAB helpers run only for Start/End styles with LAB interpolation. Fuel is linear in Quality and well within the NinoCut 1.8.0 per-pixel budget (default Quality 30 = 7 taps).

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_chromatown' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_chromatown' --out 'D:\fx\ninocut-fx-test\wave7\universe_chromatown\plugin.wasm' --no-package --json
```

License MIT. Original NinoCut DSL v3 implementation.

- Fuel note: Start/End CIELAB endpoints are converted once outside the trajectory loop (reduces per-step cost); verified all presets/default pass at 64x64 on CLI 1.8.0 (dual_colorize and twisted_ribbon fixed from fuel exhaustion).
