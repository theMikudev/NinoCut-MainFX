# BCC+ Halo

NinoCut MainFX effect `com.themikudev.mainfx.bcc_halo` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Halo** (category BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

Part of BCC Optical Diffusion, BCC+ Halo reduces contrast and adds a glow to highlights. It also softens facial blemishes and wrinkles. The effect combines a soft diffused **Halo** layer (a blurred copy of the image mixed over the source by Opacity) with a **Mist** glow built from thresholded image highlights (Add/Screen blend, Brightness, Blur X/Y, Color), followed by a **Color Correct** grade and **Mix with Original**.

### Clean-room model and formulas

1. **Unpremultiply** the RGBA source; alpha is preserved in the output.
2. **Halo passes** (2 passes, 5 taps each, nearest samples): `halo_h` = horizontal 5-tap Gaussian on premultiplied RGBA with taps at `k*BlurX` px and weights `exp(-0.5k^2)`; `halo_v` = vertical 5-tap Gaussian with `BlurY` (or `BlurX` when Blur Gang is on). Copy early-outs when a sigma <= 0.25 px, both axes are 0, or Opacity = 0.
3. **Mist passes** (2 passes, 5 taps each, nearest samples):
   - `mist_h` extracts highlights with a soft luminance threshold: `lo = max(0, Pos - Range - 0.5*Blur)`, `hi = min(1, Pos + Range + 0.5*Blur)`, `m = smoothstep(lo, hi, Y)` (Pos/Range/Blur = Matte Position/Range/Blur / 100). Emission = straight source RGB * m * Mist Color * alpha, then a horizontal 5-tap Gaussian with sigma = Mist Blur X. The pass alpha stores the (un-premultiplied) blurred highlight matte `m`. Early-outs: Brightness 0 writes zeros without sampling; Mist Blur X <= 0.25 copies the center emission.
   - `mist_v` vertically blurs the emission and the matte with `MistBlurY` (or `MistBlurX` when Mist Blur Gang is on); copy early-out when sigma <= 0.25 or both axes are 0; Brightness 0 writes zeros.
4. **Color Correct Group** (on the straight source before compositing): hue rotation around Rec.709 luma; saturation scale `1 + v/100`; brightness offset `v/100`; contrast gain `1 + v/100` around 0.5; gamma exponent `2^(-v/100)`; temperature (+ cools/bluer, - warms/redder) per-channel gain (1-0.25t, 1+0.04t, 1+0.25t); Cyan/Magenta adds ±0.18 to R/B and ∓0.18 to G; Red/Green/Blue add 0.25*v to one channel.
5. **Halo composite**: `base = mix(ccSource, haloStraight, Opacity/100)`, where `haloStraight` is the un-premultiplied `halo_v` result.
6. **Mist composite**: mist emission `M = mist_v.rgb * Brightness/100`; Add: `base + M`; Screen: `base + M - base*M`; clamped to 0..1.
7. **Mix with Original**: `final = mix(composited, cc? no: source, Mix/100)` — 0 = full effect, 100 = original source.
8. **View = Matte**: diagnostic grayscale of the blurred highlight matte `mist_v.a * alpha`, `A = alpha`.
9. **Neutral early-out** (View = Output): Mix 100, or Opacity 0 with Mist Brightness 0 and a neutral Color Correct group, returns the source untouched.
10. **Premultiply** by the preserved source alpha and clamp to RGBA8.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha / Pixel Chooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Output = final composite; Matte = blurred highlight-extraction matte. |
| blur_x | float | 12 | 0..100 px | Halo Group horizontal blur spread (Gaussian sigma). |
| blur_y | float | 12 | 0..100 px | Halo Group vertical blur spread (linked to Blur X when Blur Gang is on). |
| blur_gang | bool | true | bool | Halo Group Blur Gang. |
| opacity | float | 45 | 0..100 percent | Halo layer opacity over the graded source. |
| mist_blend | enum | "Screen" | Add, Screen | Mist glow blend mode. |
| mist_brightness | float | 70 | 0..400 percent | Mist glow intensity (0 disables the mist passes). |
| mist_blur_x | float | 30 | 0..100 px | Mist Group horizontal blur spread. |
| mist_blur_y | float | 30 | 0..100 px | Mist Group vertical blur spread (linked when Mist Blur Gang is on). |
| mist_blur_gang | bool | true | bool | Mist Group Blur Gang. |
| mist_color | color | "#ffffff" | color | Tint color of the mist highlight glow. |
| hue | float | 0 | -180..180 degrees | Hue rotation. |
| saturation | float | 0 | -100..100 percent | Saturation scale. |
| brightness | float | 0 | -100..100 percent | Additive brightness. |
| contrast | float | 0 | -100..100 percent | Contrast around 0.5. |
| gamma | float | 0 | -100..100 percent | Gamma (positive lightens). |
| temperature | float | 0 | -100..100 percent | + cooler/bluer, - warmer/redder. |
| cyan_magenta | float | 0 | -100..100 percent | + magenta, - cyan. |
| red / green / blue | float | 0 | -100..100 percent | Per-channel offsets. |
| matte_position | float | 55 | 0..100 percent | Highlight threshold center for the mist matte. |
| matte_range | float | 25 | 0..100 percent | Half-width of the soft highlight threshold. |
| matte_blur | float | 10 | 0..100 percent | Softens the threshold ramp. |
| mix_with_original | float | 0 | 0..100 percent | 0 = full effect, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC preference; no output difference in NinoCut WASM. |

No extra inputs are declared.

## Presets

`soft_halo`, `dreamy_glow`, `warm_mist`, `cool_halo`, `subtle_skin`, `high_key_mist`, `matte_view`.

## Defaults, fidelity notes, limits and fuel

The official documentation lists the controls and groups (Halo, Mist, Color Correct, Matte) but publishes no numeric defaults, ranges or internal math. All numeric defaults, the 5-tap sigma-spread Gaussian blurs, the highlight threshold window for the mist matte, the Matte view content and the Color Correct formulas are clean-room choices. `matte_blur` softens the threshold ramp instead of an extra spatial blur pass.

Performance: 4 passes of 5 nearest taps each (two halo blur passes, two mist blur passes) plus a final shader that reads the vertical passes once each and the source at most once. Early-outs: copy/zero passes when a blur axis is <= 0.25 px, Opacity = 0, or Brightness = 0; identity in the final shader when Mix = 100 or the whole effect is neutral. Fuel stays well inside the SDK 1.8.0 budget (200,000,000 base + 1024 per source pixel, capped at 2,000,000,000) for all normal frame sizes.
