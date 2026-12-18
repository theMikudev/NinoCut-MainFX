# TriTone

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_tritone` — a clean-room remake (single shader plus two tiny mask passes) of the documented Boris FX Sapphire 2027 effect **TriTone** (catalog `fx-sapphire-tritone`, category Adjust), implemented only from public research notes and control descriptions. No Boris FX or Sapphire source code, binaries or presets were used.

## Behavior

TriTone maps source-clip brightness onto a three-color gradient: darker source regions receive Color0, mid-tone regions receive Color1 and brighter regions receive Color2. The brightness values where each color is placed are set by Color0/1/2 At Bright; Softness and its two per-segment scales shape how sharp or broad the transitions are. Mix With Source blends back toward the original clip, and an optional Mask input limits the effect to white mask areas.

### Documented controls and clean-room formulas

Boris FX documents the controls below but not the internal interpolation formula. The following clean-room math is exact for this plugin:

1. **Brightness** — Rec.709 luminance of straight (unpremultiplied) source RGB: `Y = 0.2126*R + 0.7152*G + 0.0722*B` after clamping RGB to 0..1. (The docs say "source brightness" without giving coefficients.)
2. **Stops** — the three stops `Color0 At Bright`, `Color1 At Bright`, `Color2 At Bright` (defaults 0, 0.5, 1) are sorted ascending together with their colors with a stable sort, so any values are accepted even if Color1 is not between the other two. Below the lowest stop the lowest stop's color is used; above the highest stop the highest stop's color is used.
3. **Segment weight** — for a sorted segment `[lo, hi]` and brightness `Y`, let `u = clamp((Y - lo) / (hi - lo), 0, 1)`. With effective segment softness `s`:
   - `p = clamp(1 / s, 0.01, 1024)`,
   - `v = 2 * smoothstep(0, 1, u) - 1`,
   - `w = 0.5 + 0.5 * sign(v) * abs(v)^p`.
   The segment color is `mix(C_lo, C_hi, w)`. Softness 1 gives a classic smoothstep ramp across the whole segment; smaller values push `w` toward a hard step at the segment midpoint (sharper contours, more solid color regions); larger values broaden the transition tails. `w` is 0 at `u=0`, 1 at `u=1`, continuous and monotonic for every softness.
4. **Softness scaling** — effective segment softness is `Softness * Softness01` for the Color0–Color1 segment and `Softness * Softness12` for the Color1–Color2 segment. Softness values are clamped to 0.001 or greater as documented. If the stops are reordered so that Color0 and Color2 become adjacent, that segment uses `Softness * (Softness01 + Softness12) / 2`.
5. **Degenerate stops** — equal stop brightness values give zero-width segments; the higher sorted stop/color wins immediately above that brightness (deterministic tie handling, stable original order 0,1,2).
6. **Mix With Source** — `m = clamp(mix_with_source, 0, 1)`; 0 is the full TriTone result, 1 is the original source. It combines multiplicatively with the mask: effective strength `k = mask * (1 - m)`; final premultiplied RGB = `mix(source, result * alpha, k)`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Optional Mask/Matte input supplied with `--effect-input mask=<image>`. It is used only when `use_mask` is on (NinoCut switch that models the documented Mask default of None). White areas use the effect result; black areas use the Source clip. A missing input samples as 0, so keep `use_mask` off unless a mask image is supplied. |

## Mask handling

- **Mask Use** — `Luma` (default): Rec.709 luminance `0.2126*R + 0.7152*G + 0.0722*B` of the mask input's RGB channels. `Alpha`: the mask input's alpha channel only.
- **Blur Mask** — clean-room interpretation: Gaussian blur sigma in pixels (default 0.05), applied before masking as a separable 5-tap Gaussian kernel with taps at offsets `k * sigma` (`k = -2..2`, weights `exp(-0.5*k^2)`, normalized, clamp wrap). Values below 0.0001 sigma skip the blur loop and sample once. Fixed normalized tap weights avoid radius-dependent loops; large sigma spreads the mask smoothly with the same 5+5 taps.
- **Invert Mask** — off by default; when on, the blurred monochrome mask is replaced by `1 - mask` so the effect applies to black mask areas instead of white ones.

## Alpha

Input is premultiplied RGBA8. Brightness and color mapping are computed on straight RGB (`rgb / alpha`, 0 when alpha is 0); the TriTone color is clamped to 0..1 and re-premultiplied by the original alpha, then blended with the premultiplied source by the effective strength. Alpha is never modified; transparent pixels stay transparent black.

## Parameters

` + paramsTable(params) + `

## Defaults

Official documented defaults: Color0 `[0 0 0]`, Color1 `[0.5 0.5 0.5]`, Color2 `[1 1 1]`, Softness 1, Softness 12 1, Softness 01 1, Color0 At Bright 0, Color1 At Bright 0.5, Color2 At Bright 1, Mix With Source 0, Mask Use `Luma`, Blur Mask 0.05, Invert Mask off. `use_mask` is a NinoCut-only switch (default off) needed because optional NinoCut inputs sample as 0 when absent.

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| documented_default | Documented defaults: black -> gray -> white. | color0 #000000, color1 0.5 gray, color2 #ffffff, stops 0/0.5/1, softness 1/1/1, mix 0 |
| sepia | Warm sepia tritone. | color0 #1a0f08, color1 #9c6b3f, color2 #fff0d2, softness 1.25 |
| teal_orange | Cinematic teal shadows and orange midtones. | color0 #06222e, color1 #c06a3a, color2 #fff3d6, softness 1.4, stop1 0.48 |
| cold_bleach | Cold blue-gray bleach look with tighter stops. | color0 #050a12, color1 #7f96a8, color2 #ffffff, softness 0.2, scales 0.6/0.8, stops 0.12/0.45/0.9 |
| neon_tritone | High-contrast violet/magenta/cyan tritone. | color0 #10002e, color1 #ff2fb4, color2 #5ffbff, softness 2, stops 0.05/0.5/0.95 |
| soft_pastel | Broad pastel tritone. | color0 #3a2a4d, color1 #e7a7c4, color2 #fff7d6, softness 3 |
| sharp_poster | Nearly solid posterized regions. | color0 #12213a, color1 #d9a441, color2 #f7f3e3, softness 0.05, stops 0.05/0.5/0.95 |
| half_mix | Sepia blended 60% back toward the source. | sepia colors, softness 1.25, mix_with_source 0.6 |

## Caps, approximations and limitations

- NinoCut manifest sliders need finite bounds: the documented "any" brightness stops use -4..4, Softness / Softness 01 / Softness 12 use 0.001..100, and Blur Mask uses 0..256 px. The shader itself still accepts values outside those slider ranges (softness clamped to >= 0.001, blur sigma clamped to >= 0, exponent p capped to 0.01..1024).
- Sapphire's internal brightness coefficients, interpolation kernel, blur kernel, blur units and color-managed/OCIO processing are not published; the Rec.709 luminance, normalized power-smoothstep ramp, 5-tap Gaussian sigma-in-pixels blur and plain RGB interpolation above are clean-room choices. Results therefore match the documented controls and behavior qualitatively, not pixel-for-pixel.
- Sapphire's Mask input is optional and defaults to None. NinoCut cannot detect whether an optional input was supplied (absent inputs read 0), so `use_mask` (default off) stands in for "mask supplied". The mask blur passes run regardless, but their result is ignored when `use_mask` is off.
- Mocha mask/tracking shared controls, host preset load/save, motion blur and GPU framework options from the Sapphire shared control set are host-level features and are not implemented.
- Colors are interpolated without gamma/OCIO conversion and clamped to 0..1 at RGBA8 output.

## Performance and limits

- Passes: `tt_mask_h`, `tt_mask_v`, final `shader` (3 of max 8). The final shader is closed-form with one pass tap at most; mask passes use a capped 5-tap separable kernel. Luma mask mode samples at most 5 x 3 = 15 bilinear mask taps in the horizontal pass plus 5 pass taps in the vertical pass (alpha mask mode: 5 + 5); skipped entirely when blur sigma < 0.0001 (single tap). Well within the 200M fuel/frame budget at 64x64 and typical HD sizes.
- Output is RGBA8, same dimensions, deterministic per pixel and parameters; no temporal state.

## Build

`Build.exe --dir plugins\sapphire_tritone --check --json` then `Build.exe --dir plugins\sapphire_tritone --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation.
