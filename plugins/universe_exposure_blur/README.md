# Exposure Blur

NinoCut MainFX transition `com.themikudev.mainfx.universe_exposure_blur` (clean-room remake of Universe | Transitions | Exposure Blur, `help.maxon.net/rg/.../Transitions_exposure-blur.html`). Based only on public research notes (`research/parts/redgiant_u07.md`); no third-party source code was used.

## Behavior

Inputs: implicit `source` (clip A) and required image input `to` (clip B). `completion` 0..100 drives the transition. At 0% every pass and the shader short-circuit and copy `source`; at 100% they copy `to` exactly.

1. **`eb_blur_h` (rgba32f)** - Horizontal 9-tap Gauss-Hermite Gaussian blur of both clips (sigma `4 * blur_param * sin(pi*c)`, capped at 48 px; `blur` when `proportional` is on, else `horizontal_blur`), blended by completion. The `to` clip is sampled through the Dolly zoom about the frame centre (`1 + 0.005 * dolly * sin(pi*c)`, max 1.5x). Sigma <= 0.005 skips the taps.
2. **`eb_blur_v` (rgba32f)** - Vertical 9-tap Gauss-Hermite pass over `eb_blur_h` (sigma from `blur` or `vertical_blur`).
3. **`eb_zoom` (rgba32f)** - 3-tap radial zoom blur over `eb_blur_v` (center weight 0.5, +/-1 taps 0.25 each; reduced from 9 taps for SDK 1.8.0 fuel safety): samples at `(centre + (p - centre) * (1 + 0.001 * zoom_blur * sin(pi*c) * node))` with bilinear clamping when `zoom_blur` > 0.
4. **`shader`** -
   - Exposure: `gain = 2^(clamp(exposure,0,8) * sin(pi*c))` (photographic stops; default 2.0 gives 4x at midpoint, 8 gives 256x / white).
   - Tint overtone: adds `tint * (color_strength/100 * e) * (0.15 + 0.55 * luma)` to RGB before exposure.
   - Blend Mode composites the result E over the original source pixel S: **Normal** E; **Add** S+E (alpha S+E); **Screen** 1-(1-S)(1-E); **Overlay** S<0.5 ? 2SE : 1-2(1-S)(1-E).
   - All channels clamp to 0..1.

### Clean-room approximations

- Research documents the controls and examples (Exposure default 2.00 / max 8 / 0.5; Blur 0.25 and 1.5; Vertical 3; Horizontal 6; Zoom Blur 30; Dolly 0..100; Cool preset Color Strength 65 turquoise; blend modes over the original) but no formulas, kernels or defaults for most controls. The sigma scale (4 px per unit, 48 px cap), Gauss-Hermite 9-tap kernels, zoom factor, exposure stop curve, tint overtone formula, Dolly zoom factor (max 1.5x), Blend Mode option list and formulas are original clean-room choices.
- Blur is computed on the mixed clips rather than separately weighted blends; alpha is blurred with RGB and left unboosted. Add/Screen/Overlay act on premultiplied values.
- Fuel: when both blur axes and zoom blur are active the passes use 9 taps (H) + 9 taps (V) + 3 taps (zoom) per channel (bilinear); zero sigma skips its taps, endpoints cost one copy per pass. The 3-tap zoom pass keeps all presets (incl. `zoom_blur`, `soft_whiteout`) within the 64x64 SDK 1.8.0 budget; HD/full-frame sampling remains fuel-limited.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Transition progress; 0 = source, 100 = to. |
| exposure | float | 2 | 0..8 stops | Mid-transition exposure boost (2^(Exposure * envelope)). |
| proportional | bool | true | bool | Links H/V blur to the single `blur` slider. |
| blur | float | 0.5 | 0..5 | Isotropic blur while Proportional is on. |
| vertical_blur | float | 3 | 0..20 | Vertical blur while Proportional is off. |
| horizontal_blur | float | 6 | 0..20 | Horizontal blur while Proportional is off. |
| zoom_blur | float | 0 | 0..100 | Radial zoom blur strength. |
| dolly | float | 0 | 0..100 | Zoom of clip B toward the camera (max 100). |
| color_strength | float | 0 | 0..100 | Strength of the tint overtone. |
| tint | color | #40e0d0 | color | Overtone tint colour. |
| blend_mode | enum | Normal | Normal / Add / Screen / Overlay | Blend over the original source image. |

## Presets

`exposure_default`, `zoom_blur` (Zoom Blur 30), `cool` (turquoise tint, Color Strength 65, Screen), `horizontal_streak` (Vertical 3 / Horizontal 6), `soft_whiteout` (Exposure 5, Zoom Blur 45, Dolly 50, warm tint).

## Inputs and output

- Inputs: implicit `source`; `to` (role `image`, required) = clip B.
- Output: `rgba8`, same dimensions. Animate `completion` 0 -> 100 and pass `--effect-input to=shotB.png`.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_exposure_blur' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_exposure_blur' --out 'D:\fx\ninocut-fx-test\wave5\universe_exposure_blur\plugin.wasm' --no-package --json
```

License MIT.
