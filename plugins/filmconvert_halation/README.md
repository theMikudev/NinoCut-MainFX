# Halation

NinoCut MainFX effect `com.themikudev.mainfx.filmconvert_halation` (catalog `fx-filmconvert-halation`, FilmConvert category, vendor FilmConvert).

Clean-room remake inspired by the public FilmConvert Halation product description: a red glow / halo around bright parts of the image, mimicking light that passes through the film emulsion, refracts off the anti-halation backing and re-exposes the red-sensitive layer. Standalone input gamma selection lets the effect run in color-managed workflows (sRGB, Linear, Rec.709, ACEScg, DCI-P3).

## Behavior and formulas

1. **Decode** (`hal_prep` pass): unpremultiply the source, clamp 0..1 and decode each channel to working light with the selected `input_gamma`:
   - `sRGB`: standard piecewise sRGB EOTF (0.04045 / 12.92 / 2.4).
   - `Linear` and `ACEScg`: identity (scene-linear, gamma 1.0; no primaries matrix is applied).
   - `Rec.709`: ITU-R BT.709 piecewise curve (0.081 / 4.5 / 0.45).
   - `DCI-P3`: pure gamma 2.6.
2. **Highlight energy**: luminance `L = 0.2126 R + 0.7152 G + 0.0722 B` in working light. With `highlights_only` enabled the mask is `m = smoothstep(threshold, threshold + threshold_softness, L)`; otherwise `m = 1`. Stored energy is `E = m * L * source_alpha`.
3. **Separable spread** (`hal_h`, `hal_v`): 5-tap Gaussian-weighted blur per axis with tap offsets `k * sigma`, `sigma = radius / 2`, `k = -2..2`, weights `[0.1353, 0.6065, 1, 0.6065, 0.1353]` normalized by their sum (effective Gaussian sigma `≈ 0.48 * radius` pixels). For `radius < 0.002` the blur is skipped. Boundary taps use clamped bilinear sampling.
4. **Tint and composite** (final shader): glow `G_c = E_blur * halo_color_c * amount * alpha` (premultiplied, constrained to source alpha). In working light, **Add** is `O_c = L_c + G_c` and **Screen** is `O_c = L_c + G_c - L_c * G_c`. Result is clamped 0..1, encoded with the inverse input-gamma curve, multiplied by alpha and clamped to `[0, alpha]`. Alpha is passed through unchanged; fully transparent pixels stay transparent.

The "light tracing" and camera-pack adaptation mentioned in FilmConvert's marketing copy are not publicly specified; this remake uses the canonical threshold-blur-tint composite above with clean-room defaults.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input_gamma | enum | "sRGB" | sRGB, Linear, Rec.709, ACEScg, DCI-P3 | Color space / gamma of the source footage. Linear and ACEScg decode as scene-linear (alpha 1.0); DCI-P3 uses gamma 2.6. |
| amount | float | 1 | 0..4 (x) | Strength of the halation glow added over the image. |
| radius | float | 18 | 0..200 (pixels) | Halation spread radius in pixels (tap spacing = radius/2, effective sigma ~ 0.48 * radius). |
| threshold | float | 0.6 | 0..1 | Working-space luminance above which light contributes to halation. |
| threshold_softness | float | 0.25 | 0.001..1 | Width of the smoothstep roll-off above the highlight threshold. |
| halo_color | color | "#ff3b1f" | color | RGB weighting of the halation glow (red-dominant by default). |
| highlights_only | bool | true | bool | When enabled only highlights above the threshold contribute; when disabled the whole image light emits halation. |
| composite | enum | "Add" | Add, Screen | How the halation glow is combined with the image. |

## Presets

| Preset | Description |
| --- | --- |
| subtle_35mm | Gentle screened red fringe for daylight footage. |
| classic_35mm | Default additive red-orange halation around highlights. |
| strong_red | Dense saturated red glow for night and neon shots. |
| wide_diffusion | Broad soft halo spreading far from bright sources. |
| linear_hdr | Scene-linear workflow variant for HDR/ACEScg plates. |

## Defaults and notes

- Defaults: `input_gamma` sRGB, `amount` 1.0, `radius` 18 px, `threshold` 0.6, `threshold_softness` 0.25, `halo_color` #ff3b1f, `highlights_only` true, `composite` Add.
- **Inputs**: only the implicit `source`; no extra image, map or matte inputs.
- **Output**: `rgba8`, dimensions `same`, premultiplied RGBA.
- **Cost**: 3 passes (prep + 5-tap horizontal + 5-tap vertical scalar blur) and a final shader; 10 bilinear taps per pixel for the blur, constant-time regardless of radius, inside the 200M fuel budget.
- **Caps / approximations**: `amount` capped 0..4, `radius` capped 0..200 px, `threshold` 0..1, `threshold_softness` 0.001..1. The 5-tap separable kernel is a Gaussian approximation (no true infinite Gaussian tail); source RGBA8 input limits dynamic range to 0..1, so HDR values are clipped before decoding; the effect is single-frame (no temporal trail). Alpha handling, exact camera-pack response, and channel-specific emulsion physics are not documented by the vendor and are approximated as described.
