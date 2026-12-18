# Gamma

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_gamma` (catalog `fx-sapphire-gamma`). Clean-room 1:1 remake of **Boris FX Sapphire 2027 -> Adjust -> Gamma** (plug-in identifier `S_Gamma`), written from the public Boris FX documentation only. No vendor code, presets or assets were used; all formulas below are the clean-room NinoCut implementation.

Applies gamma correction to the input clip with independent red/green/blue adjustment, then applies Scale Lights and Offset Darks. Adjusting **From Gamma** produces the inverse effect of adjusting **Gamma**. An optional Matte input limits the effect with Luma or Alpha mask extraction, mask blur and mask inversion.

## Formula (per channel c in R, G, B)

Input is premultiplied RGBA8: RGB = P, alpha = a in 0..1. The plugin unpremultiplies to straight color `s_c = clamp(P_c / a, 0, 1)` (0 when a = 0), processes straight RGB, then re-premultiplies by the unchanged source alpha.

1. **Effective gamma**
   - Master: `Gm = clamp(Gamma, 0.1, 10) / clamp(From Gamma, 0.1, 10)`
   - Per channel: `G_c = clamp(Gm * clamp(Gamma_ch, 0.1, 10) / clamp(From Gamma_ch, 0.1, 10), 0.01, 100)`
   - Gamma response: `g_c = pow(s_c, 1 / G_c)`. Values of Gamma above 1.0 brighten mid-tones (`0.5 -> 0.707` at Gamma 2), values below 1.0 darken them (`0.5 -> 0.25` at Gamma 0.5), 1.0 is identity. From Gamma divides Gamma, so `Gamma 1.0, From Gamma 2.2` gives `G = 0.4545` and `g = s^2.2` (`0.5 -> 0.218`), i.e. the inverse of Gamma 2.2.
2. **Scale Lights** (after gamma)
   - `L_c = max(Scale Lights, 0) * max(Scale Lights_ch, 0)`
   - `g_c = g_c * L_c`
3. **Offset Darks** (after Scale Lights)
   - `O_c = clamp(Offset Darks, -8, 2) + clamp(Offset Darks_ch, -8, 2)`
   - `out_c = clamp(g_c + O_c, 0, 1)`. Offset Darks is a constant additive pedestal per channel: negative values deepen blacks and increase contrast, positive values lift blacks; the visual effect is strongest in the darker regions.
4. **Mask / matte blending (optional)**
   - When **Use Matte Input** is off (default), the mask `m = 1` and the effect applies to the whole frame. The input named `matte` (role `matte`, optional, supplied with `--effect-input matte=<image>`) is ignored.
   - When **Use Matte Input** is on, the matte is converted to a monochrome mask at each pixel: **Mask Use = Luma** gives `0.2126*R + 0.7152*G + 0.0722*B` of the matte RGB; **Mask Use = Alpha** uses the matte alpha only.
   - **Blur Mask** > 0 blurs that monochrome mask with a separable 5-tap Gaussian: sigma in pixels `sigma = Blur Mask * 0.25 * min(width, height)`; horizontal pass then vertical pass with taps at offsets `k * sigma`, `k = -2..2`, weights `exp(-0.5*k^2)` normalized to `[0.0545, 0.2442, 0.4026, 0.2442, 0.0545]`, bilinear sampling with clamped edges. Sigma below 0.1 px reduces to a single nearest sample.
   - **Invert Mask** replaces `m` with `1 - m` (effect applies where the matte is black).
   - Final straight color: `c_out = mix(s_c, out_c, m)` (white matte areas use the effect result, black matte areas use the source). Re-premultiplied output: `RGB = c_out * a`.
5. **Alpha** is copied unchanged (`a_out = a`), clamped to 0..1. Color math is performed on straight RGB only, so the gamma curve is not biased by partial coverage.

Defaults (all gamma, from-gamma and scale values 1, all offsets 0, blur mask 0.05, Luma, invert off, matte off) are an exact identity.

### Worked examples (opaque pixel, straight 0.5)

- `gamma = 2.0`: `0.5^(1/2) = 0.7071` (RGBA8 `180`).
- `gamma = 0.5`: `0.5^(1/0.5) = 0.25` (RGBA8 `64`).
- `from_gamma = 2.2` (gamma 1): `0.5^(2.2) = 0.2176` (RGBA8 `56`).
- `gamma = 2.0, scale_lights = 1.1, offset_darks = -0.05`: `0.7071 * 1.1 - 0.05 = 0.7278`.
- `gamma_red = 1.2, gamma_blue = 0.85` with default master: `G_R = 1.2`, `G_B = 0.85`; green unchanged; red mid-tones brighten, blue mid-tones darken.
- Semi-transparent pixel `a = 0.5`, straight source `0.5`, Gamma 2: straight result `0.7071`, output RGB = `0.3536`, alpha stays `0.5`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| gamma | float | 1 | 0.1..10 | Master gamma for all channels. Greater than 1.0 brightens mid-tones, less than 1.0 darkens them, 1.0 leaves the input unchanged. Effective master gamma = Gamma / From Gamma. |
| gamma_red | float | 1 | 0.1..10 | Brightens (above 1) or darkens (below 1) the red mid-tones; multiplies the effective master gamma for the red channel. |
| gamma_green | float | 1 | 0.1..10 | Brightens or darkens the green mid-tones; multiplies the effective master gamma for the green channel. |
| gamma_blue | float | 1 | 0.1..10 | Brightens or darkens the blue mid-tones; multiplies the effective master gamma for the blue channel. |
| from_gamma | float | 1 | 0.1..10 | Divides Gamma by this value before processing (effective master gamma = Gamma / From Gamma). Produces the inverse effect of changing Gamma. |
| from_gamma_red | float | 1 | 0.1..10 | Divides Gamma Red by this value before processing. |
| from_gamma_green | float | 1 | 0.1..10 | Divides Gamma Green by this value before processing. |
| from_gamma_blue | float | 1 | 0.1..10 | Divides Gamma Blue by this value before processing. |
| scale_lights | float | 1 | 0..10 | Master brightness multiplier applied after the gamma correction; multiplies the per-channel Scale Lights values. |
| scale_lights_red | float | 1 | 0..10 | Scales red by this amount after the gamma correction. |
| scale_lights_green | float | 1 | 0..10 | Scales green by this amount after the gamma correction. |
| scale_lights_blue | float | 1 | 0..10 | Scales blue by this amount after the gamma correction. |
| offset_darks | float | 0 | -8..2 | Gray value added to every channel after gamma and Scale Lights (constant pedestal that mostly affects darker regions). Negative increases contrast, positive lifts blacks. Adds to per-channel Offset Darks. |
| offset_darks_red | float | 0 | -8..2 | Red value added after gamma and Scale Lights (added to Offset Darks). |
| offset_darks_green | float | 0 | -8..2 | Green value added after gamma and Scale Lights (added to Offset Darks). |
| offset_darks_blue | float | 0 | -8..2 | Blue value added after gamma and Scale Lights (added to Offset Darks). |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional matte input is converted to a monochrome mask: Luma (Rec.709 luminance of matte RGB) or Alpha (matte alpha only). Used when Use Matte Input is on. |
| blur_mask | float | 0.05 | 0..10 | Gaussian blur of the matte mask before use (no effect unless the matte is used). NinoCut clean-room mapping: sigma in pixels = blur_mask * 0.25 * min(width, height), evaluated with a separable 5-tap Gaussian. |
| invert_mask | bool | false | bool | Invert the mask so the effect applies where the matte is black instead of white. No effect unless the matte is used. |
| use_matte | bool | false | bool | NinoCut adapter for Sapphire optional Mask input: off = apply to the whole frame (matte ignored, since an unsupplied NinoCut input samples as 0); on = mask is read from --effect-input matte=<image> (white = effect, black = source). |

## Presets

| Preset | Description |
| --- | --- |
| `brighten_midtones` | Gamma 2.0: square-root response lifting mid-tones. |
| `darken_midtones` | Gamma 0.5: squared response deepening mid-tones. |
| `warm_tone` | Gamma Red 1.2, Gamma Blue 0.85, Scale Lights 1.03, Offset Darks -0.02. |
| `cool_tone` | Gamma Red 0.85, Gamma Blue 1.2, Scale Lights 1.03. |
| `contrast_crush` | Gamma 1.4, Scale Lights 0.9, Offset Darks -0.06. |
| `faded_lift` | Gamma 0.9, Scale Lights 0.95, Offset Darks 0.08. |
| `linearize_2_2` | From Gamma 2.2 (effective gamma 0.4545). |
| `masked_warm` | Use Matte Input on, Luma mask, Blur Mask 0.3, Invert Mask on, Gamma Red 1.25, Gamma Blue 0.8, Scale Lights 1.05, Offset Darks -0.03. Supply `--effect-input matte=<image>`. |

## Clean-room notes, approximations and caps

- Boris FX documents the controls, defaults and ranges listed above but not the internal equations. The canonical gamma formula `pow(v, 1/G)` with `G = Gamma / From Gamma` is chosen so that Gamma > 1 brightens mid-tones and From Gamma inverts Gamma, exactly as documented; per-channel gamma controls multiply the effective master gamma and per-channel offsets add to the master offset (clean-room combination rule).
- **Offset Darks** is implemented as a constant additive pedestal after Scale Lights, not as a luma-weighted shadow mask; the documentation's "darker regions" wording is matched visually because a constant lift changes dark tones the most.
- **Blur Mask** units are not documented. NinoCut maps it to Gaussian sigma `= Blur Mask * 0.25 * min(width, height)` pixels (default 0.05 -> 0.8 px at 64x64, 13.5 px at 1080p) and evaluates it with a clamped-edge separable 5-tap Gaussian approximation.
- **Use Matte Input** is a NinoCut ABI adapter, not a Sapphire control: Sapphire's Mask input defaults to None, but an unsupplied image input samples as 0 in NinoCut, so the toggle keeps the default (off) equal to a full-frame effect while allowing the optional `matte` input to act as the documented Mask (white = effect, black = source).
- **Caps**: Gamma, From Gamma and their RGB variants are clamped to 0.1..10 in the shader (as declared); Scale Lights values are floored at 0 and declared up to 10; Offset Darks values are clamped to -8..2; Blur Mask is clamped to 0..10; effective channel gamma is clamped to 0.01..100.
- Output is RGBA8, same dimensions, premultiplied, clamped 0..1. No temporal state, noise or host imports; deterministic per pixel. Cost is 2 separable mask passes (at most 5 bilinear taps per pass) plus the final per-pixel closed-form shader.
- Vendor presets and Mocha/UI widget controls (Load/Save Preset, Mocha tracking, on-screen widgets, OCIO host controls) are not reproduced; NinoCut presets are the clean-room sets above.

## Sources

- https://borisfx.com/documentation/sapphire/ae/gamma/
- https://borisfx.com/documentation/sapphire/ae/summary-index/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/products/sapphire/

## Build

~~~pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_gamma' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_gamma' --json
~~~

License MIT. Original clean-room NinoCut DSL v3 implementation; not affiliated with or endorsed by Boris FX.
