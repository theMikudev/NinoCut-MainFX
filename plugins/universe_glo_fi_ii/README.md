# Glo Fi II

NinoCut MainFX effect `com.themikudev.mainfx.universe_glo_fi_ii` - a clean-room remake of Maxon/Red Giant **Universe - Glo Fi II** (catalog `fx-rg-universe-glo-fi-ii`, category Blurs and Glows, refactored glow engine), implemented only from public documentation notes in `research/parts/redgiant_u01.md` / `research/docs/maxon/Blurs-and-Glows-glo-fi-ii.md`. No third-party source code, binaries or presets were used.

## Behavior

A self-animating, fractal-based glow for text. Two blur layers (primary Gaussian bloom + directional Streak layer), optional Post Glow, a tri-tone Color Map and additive compositing. Output is premultiplied RGBA8 at source dimensions.

1. **`g2_prep` (rgba32f) - Source Pattern + emission.** Phase `phase = 2*pi*mod(time*speed/loop_duration, 1)`; frequency `freq = 0.012 * source_scale/100` per px (source_scale 0 -> no variation, constant pattern); seed = `31 + round(random_seed)`; scroll = (scroll_x, scroll_y) * 0.02. Pattern `pv = clamp(0.5 + (fbm2(x*freq + scroll_x*0.02 + 0.8 cos(phase), y*freq + scroll_y*0.02 + 0.8 sin(phase), seed, 3) - 0.5)*(1 + source_contrast/250), 0, 1)`. Brightness `b` gates the source (`lo = 1 - b/10`, `gate = smoothstep(lo, lo+0.2, pv)` when `pv > lo` and `b > 0`; 0 = no glow). Output = premultiplied source RGB * gate, alpha = max channel.
2. **`g2_gauss_h` / `g2_gauss_v` (rgba32f) - primary Gaussian bloom.** 5-tap kernel weights `0.06, 0.24, 0.40, 0.24, 0.06` at `k*step`, `step = gaussian_blur_size * 0.5` px (H then V). Step < 0.01 copies (early-out).
3. **`g2_streak` (rgba32f) - directional Streak layer.** 5-tap kernel along the Directional Blur axis (Horizontal = X, Vertical = Y; None copies the bloom), `step = streak_blur_size * 0.5 * 1.4` px; applies to `g2_gauss_v`.
4. **`g2_post` (rgba32f) - Post Glow source.** Computes `primary = bloom*gaussian_blur_mix + streak*streak_blur_mix` (streak only when Directional Blur is not None) and, when `post_glow > 0`, a 5-tap cross blur (center 0.36, axial 0.16 at +/- (3 + post_glow*0.6) px) of the primary glow; alpha stores luminance.
5. **`shader`**:
   - Primary = `g2_gauss_v` * gaussian_blur_mix + `g2_streak` * streak_blur_mix (only if Directional Blur is Horizontal/Vertical). Energy E = primary + `g2_post` * (post_glow/100) * 1.2.
   - Allow HDR Results: off clamps E per channel to 0..1 before colorizing (remapped non-HDR); on keeps unclamped energy (final RGBA8 clamp still applies at output).
   - Luminance `lum = luma(E)`; gradient coordinate `t = clamp(lum*1.8, 0, 1)`. Color Map: **Chlorophyll** (highlights #eaffd0, midtones #4fd66b, shadows #0a3d1a), **Nostalgic** (#ffe066, #ff7ac8, #6a2c91), **Ice** (#ffffff, #9fe6ff, #1650b0), **H Warm** (#fff0d0, #ff9a5a, #7a2a1e), or **Custom** (uses the Highlights/Midtones/Shadows color params, whose defaults equal the Chlorophyll values). Colors are interpolated Shadows -> Midtones (t 0..0.5) -> Highlights (t 0.5..1), then desaturated/saturated around luma by `saturation/100`.
   - Glow G = colorized * lum * boost * 2.4 * glow_mix/100; glow alpha Ag = clamp(max(G)). Source S = premultiplied source, alpha As. Additive composite `out = clamp((1-As)G + (1-Ag)S + As*Ag*min(S/As + G/Ag, 1), 0, ao)`, `ao = Ag + As - Ag*As` (equals S + G over opaque pixels and pure G over transparency).

### Clean-room approximations and limitations

- Docs list the controls and a few examples (Gaussian size 20 -> 200, Gaussian Mix 70, Streak sizes 20, Streak Mix 100/70, Color Map names Chlorophyll/Nostalgic/Ice/H Warm, 12 color schemes x 3 orientations = 36 presets, Scale 100 -> 1000, Feather/Threshold none) but publish no algorithm, noise, defaults, full scheme palette, preset names or formulas. The 3-octave fbm2 pattern, circular loop drift, brightness gate, 5-tap kernels (Gaussian H/V, directional streak, 5-tap Post Glow cross), luminance colorization, saturation, energy factor 2.4, additive composite, heat colors, all defaults and the 10 preset names are original clean-room choices.
- Only 4 of the 12 documented color schemes are named in the docs (Chlorophyll, Nostalgic, Ice, H Warm); the plugin ships those four plus Custom, and 10 presets covering them across Gaussian/Horizontal/Vertical instead of all 36.
- Color Map parameter values do not rewrite the Colorize swatches; when Color Map is not Custom the scheme colors are used directly and the swatches are ignored. Choose Custom to use the swatches.
- Allow HDR Results only changes whether glow energy is clamped to 0..1 before colorizing; RGBA8 output always clamps at the end (use `glo_fi`/`universe_glow` for HDR-oriented workflows if needed).
- Streak blur is a 5-tap one-dimensional blur starting from the Gaussian bloom; no extra directional streak seeding pass.
- No mask group is documented for Glo Fi II and none is implemented. No extra inputs.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| color_map | enum | Chlorophyll | Chlorophyll / Nostalgic / Ice / H Warm / Custom | Colorize |
| loop_duration | float | 4 | 0.1..60 | Modify the Effect |
| speed | float | 3 | 0..50 | Modify the Effect |
| brightness | float | 4 | 0..10 | Modify the Effect |
| boost | float | 1.8 | 0..10 | Modify the Effect |
| directional_blur | enum | None | Horizontal / Vertical / None | Blur |
| gaussian_blur_size | float | 20 | 0..200 | Blur |
| gaussian_blur_mix | float | 100 | 0..100 | Blur |
| streak_blur_size | float | 20 | 0..200 | Blur |
| streak_blur_mix | float | 100 | 0..100 | Blur |
| highlights | color | #eaffd0 | bool | Colorize |
| midtones | color | #4fd66b | bool | Colorize |
| shadows | color | #0a3d1a | bool | Colorize |
| saturation | float | 100 | 0..200 | Colorize |
| post_glow | float | 15 | 0..100 | Modify the Effect |
| source_contrast | float | 0 | -500..500 | Source Pattern |
| source_scale | float | 100 | 0..1000 | Source Pattern |
| scroll_x | float | 0 | -100..100 | Source Pattern |
| scroll_y | float | 0 | -100..100 | Source Pattern |
| random_seed | float | 7 | 0..1000 | Source Pattern |
| glow_mix | float | 100 | 0..100 | Modify the Effect |
| allow_hdr_results | bool | false | bool | Modify the Effect |

## Inputs and output

- Implicit `source` RGBA8 premultiplied only; no extra inputs.
- Output: `rgba8`, same dimensions as the source; premultiplied RGBA8.

## Presets

`chlorophyll_gaussian`, `chlorophyll_horizontal`, `chlorophyll_vertical`, `nostalgic_gaussian`, `nostalgic_horizontal`, `nostalgic_vertical`, `ice_gaussian`, `ice_vertical`, `h_warm_gaussian`, `h_warm_horizontal`.

## Fuel and performance

6 passes (`g2_prep`, `g2_gauss_h`, `g2_gauss_v`, `g2_streak`, `g2_post`, `shader`). Per pixel: 1 `fbm2` (3 octaves) in prep; 5 bilinear taps x 4 channels in H, V and (when direction not None) Streak; Post Glow pass copies when post_glow <= 0.01, otherwise 5 taps x 3 channels computed from 2 pass reads per axis; shader reads bloom, streak and post-center. Early-outs: zero blur steps copy, Directional Blur None skips streak taps and streak mixing, zero Post Glow copies in `g2_post`. All kernels <= 5 taps.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glo_fi_ii' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_glo_fi_ii' --out 'D:\fx\ninocut-fx-test\wave8\universe_glo_fi_ii\plugin.wasm' --no-package --json
```

License MIT.
