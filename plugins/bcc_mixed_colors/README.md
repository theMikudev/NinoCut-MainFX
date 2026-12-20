# BCC Mixed Colors

NinoCut MainFX effect `com.themikudev.mainfx.bcc_mixed_colors` — clean-room v3 implementation of **BCC Mixed Colors** (Boris FX Continuum 2027, category *BCC Textures*).

Produces a deterministic animated color-noise map made of distinct, irregularly mixed color patches. The pattern can be transformed, rotated, balanced per channel and composited over footage with normal or apply-mode blending; with Normal mode, 100% opacity and Source Alpha off it is a pure color-noise generator.

## Documentation mapping

| Documented control | Implementation |
| --- | --- |
| Offset XY | `offset` vec2 (default [0,0]): shifts through the procedural noise in pattern tiles along X and Y. |
| Scale X and Y / Lock to Scale X | `scale_x`, `scale_y` (0.05..8), `lock_to_scale_x` bool: when locked, Scale Y follows Scale X. |
| Rotation | `rotation` -180..180 degrees around the frame center. |
| Brightness / Contrast | `brightness` -100..100 (additive /100), `contrast` 0..400% around 0.5 (100 = neutral). |
| Red / Green / Blue Balance | `red_balance`, `green_balance`, `blue_balance` 0..200% relative channel intensity. |
| Detail | `detail` 0..100%: controls boundary jaggedness via 3D fbm octaves (1..4) and a domain warp (up to 2 octaves, amplitude 0.55 × detail). |
| Coarseness | `coarseness` 0..100%: number/size of color patches; maps to noise frequency `0.85 + 4.6 * coarseness`. |
| Mutation | `mutation` 0..100 steps: moves through the 3D noise along Z by `0.22 * mutation`. |
| Source Alpha | `source_alpha` bool (default true): masks the texture by source alpha and preserves source alpha; off ignores source alpha and outputs opaque full-frame noise. |
| Opacity | `opacity` 0..100%: texture strength. |
| Apply Mode | `apply_mode`: Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference. |
| Apply Mix | `apply_mix` 0..100%: blends the chosen Apply Mode with the Normal layer result; 0 makes Apply Mode behave as Normal, 100 uses the selected Apply Mode fully. |

Boris FX does not publish numeric defaults, ranges, internal formulas or preset names. Defaults, bounds, presets and formulas are clean-room choices. Mocha/Pixel Chooser masks, Compare Mode, host controls and FX Editor preset management are omitted.

## Formulas (clean-room)

1. **Coordinates.** With `(x+0.5, y+0.5)`, centered coordinates are `nx = (u - 0.5) * (W/H)`, `ny = v - 0.5`. Rotate by Rotation, scale X/Y (Y follows X when locked), then add Offset XY to get `(bx, by)`.
2. **Detail & mutation.** `d = detail/100`, octave count `N = 1 + round(3d)` (1..4), `z = 0.22 * mutation`. If `1.1*d > 0`, add a 2-octave fbm domain warp:
   `wx = 1.1*d * (fbm3(1.15*bx + 5.2, 1.15*by + 9.1, 0.7*z + 1.1, seed+31, 2) - 0.5)`, and similarly `wy` with offsets `(17.4, 2.6, 6.3, seed+53)`. Low Detail gives smooth curvilinear boundaries; high Detail gives rough, intricate boundaries.
3. **Three channel fields.** Frequency `f = 0.85 + 4.6 * coarseness/100`, `(ux, uy) = f * (bx + wx, by + wy)`. Three independent 3D fbm fields (seed constant 13.7) sample `(ux+4.1, uy+1.7, z)`, `(ux+19.3, uy+7.9, z+2.4)` and `(ux+31.7, uy+23.1, z+4.8)` with seeds `16.7, 30.7, 54.7` and N octaves. Each value is stretched to 0..1 via `v = clamp(0.5 + (fbm - 0.5) * 2.4, 0, 1)`.
4. **Patch quantization.** Each channel passes through `q(v) = 0.08` if `v < 0.40`, `0.50` if `0.40 <= v < 0.60`, else `0.92`, plus a small continuous residual `0.20 * (v - 0.5)`, clamped 0..1. Independent per-channel quantization creates up to 27 distinct mixed color combinations (3^3) inside smooth gradient patches.
5. **Balance and tone.** Multiply R/G/B by their Balance percentages (clamped 0..1), then apply `c' = clamp((c - 0.5) * contrast/100 + 0.5 + brightness/100, 0, 1)`.
6. **Apply & opacity.** For each channel, `A = mix(C, B(mode, S, C), apply_mix)`, where `S` is straight source RGB, `C` is texture RGB, and `B` is the apply-mode blend (Normal → C; Add → S+C; Screen → 1-(1-S)(1-C); Multiply → S*C; Overlay → S<0.5 ? 2SC : 1-2(1-S)(1-C); Darken → min; Lighten → max; Soft Light → Pegtop; Hard Light → C<0.5 ? 2SC : 1-2(1-S)(1-C); Difference → |S-C|, each clamped). Mask `m = source_alpha ? source alpha : 1`; effective strength `e = opacity/100 * m`; output straight `O = mix(S, A, e)`. Output alpha is source alpha when Source Alpha is on, otherwise 1; RGB is premultiplied by that alpha.

## Alpha, colour and early-outs

Input/output are premultiplied RGBA8. RGB is unpremultiplied when source alpha > 1e-6 and clamped 0..1. If `opacity <= 0`, the source is returned unchanged immediately. With Source Alpha on, fully transparent pixels return transparent zeros without generating noise. With Source Alpha off and Normal mode at 100% opacity, alpha becomes 1 and the result is a full-frame color map. Color parameters are ignored in favor of texture colors.

## Caps, approximations and fuel

- **Bounded noise**: N is 1..4 octaves for each of the three channel fields; the optional warp uses two 2-octave fields. At Detail = 0 the warp is skipped entirely and each field is a single 3D value-noise octave. At the default Detail 50, N = 3 (9 channel octave evaluations + 4 warp octave evaluations = 13 per pixel). Worst case at Detail > 83% is 16 3D noise-octave evaluations per pixel. There are no texture-neighborhood taps.
- **Early-outs**: Opacity 0 returns source; Source Alpha on + alpha 0 returns transparent zeros; Detail 0 skips domain warping; Apply Mix behaves as a single mix between Normal layer and mode result.
- **Approximations**: the vendor's color-noise algorithm, patch palette and defaults are unpublished. This clean-room version uses three quantized 3D fbm fields to obtain mixed patches, a three-level per-channel posterizer with continuous residual, and a simple domain warp for jagged boundaries. "Mutation" is implemented as a Z-axis translation of the 3D noise. Apply Mix here blends the selected Apply Mode result with the Normal *layer* result (not with the untouched source); at Apply Mix 0 the selected Apply Mode has no effect. Offset XY uses one pattern tile = the centered, aspect-corrected frame-height coordinate unit.
- **Fuel** scales linearly with pixel count and octave count. Default 1080p is comfortably under the host's 2e9 hard cap; Detail 100 at high resolutions is the heaviest path. No manifest fuel override is available.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| offset | vec2 | [0,0] | pattern tiles | Shifts through the color noise along X/Y. |
| scale_x | float | 1 | 0.05..8 x | Horizontal pattern scale (also drives Scale Y when locked). |
| scale_y | float | 1 | 0.05..8 x | Vertical pattern scale (ignored when locked). |
| lock_to_scale_x | bool | true | true/false | Makes Scale Y follow Scale X. |
| rotation | float | 0 | -180..180 degrees | Pattern rotation about frame center. |
| brightness | float | 0 | -100..100 % | Additive tone offset (value/100). |
| contrast | float | 100 | 0..400 % | Contrast around 0.5. |
| red_balance | float | 100 | 0..200 % | Relative red channel intensity. |
| green_balance | float | 100 | 0..200 % | Relative green channel intensity. |
| blue_balance | float | 100 | 0..200 % | Relative blue channel intensity. |
| detail | float | 50 | 0..100 % | Boundary jaggedness: octaves 1..4 + domain warp. |
| coarseness | float | 35 | 0..100 % | Number/size of color patches via frequency 0.85..5.45. |
| mutation | float | 0 | 0..100 steps | Z-axis travel through the 3D noise (×0.22). |
| source_alpha | bool | true | true/false | Mask texture by source alpha and preserve it; off generates opaque full-frame map. |
| opacity | float | 70 | 0..100 % | Texture strength. |
| apply_mode | enum | Overlay | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference | Blend operation over the source. |
| apply_mix | float | 100 | 0..100 % | Blend of Apply Mode with Normal layer result (0 = Apply Mode has no effect). |

Inputs: none. Output: RGBA8 at source dimensions.

## Presets

| Preset | Description |
| --- | --- |
| color_noise_map | Pure full-frame color noise map: Normal, 100% opacity, Source Alpha off, 110 contrast. |
| camouflage_patches | Broad soft patches over footage with Overlay at 65% opacity, rotated 15°. |
| marble_flow | High-detail marbled boundaries, non-proportional scale, Soft Light at 75%. |
| neon_mutation | Mutated high-contrast blue-leaning patches added with Add mode. |
| tiny_tiles | Small fine patches shifted by fractional offset tiles, Overlay at 55%. |
| soft_color_wash | Large low-detail pastel patches as a gentle Soft Light wash. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_mixed_colors' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_mixed_colors' --out 'D:/fx/ninocut-fx-test/wave20/bcc_mixed_colors/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-mixed-colors/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
