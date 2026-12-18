# BCC+ Blur

NinoCut MainFX effect `com.themikudev.mainfx.bcc_blur` (catalog `fx-bcc-bcc-blur-bcc-blur`). Clean-room 1:1 remake of the documented Boris FX Continuum 2027 **BCC+ Blur** filter (category BCC Blur), built only from public research notes in `research/parts/third_continuum.md` and `research/docs/shared_bcc.md`; no vendor source code was used.

BCC+ Blur emulates the look of shooting in soft focus or with lens diffusion. It offers four blur styles (Blur Quality) and can blur the horizontal and vertical components of the image independently (Blur, Blur X, Blur Y).

## Behavior and formulas (explicit NinoCut definition)

The blur is separable: a horizontal pass (`blur_h`, rgba32f) followed by a vertical pass (`blur_v`, rgba32f), then a final RGBA8 shader that applies Mix with Original.

- **Amounts:** `amt_x = clamp(blur, 0, 60) * clamp(blur_x, 0, 2)`, `amt_y = clamp(blur, 0, 60) * clamp(blur_y, 0, 2)`. Blur is the master amount in pixels; Blur X and Blur Y are per-axis scale multipliers (0 disables an axis, 1 is neutral, 2 doubles support up to 120 px per axis).
- **Kernel (1D, per axis with amount R):** each axis uses one capped loop over k = -3..3 (7 iterations) with bilinear sampling at offset `k * fac * R` and normalized weights:
  - **Box** (5 taps, k = -2..2, fac = 0.4, offsets -0.8R..+0.8R): uniform weight 1/5 = 0.2 (midpoint-rule box average, the fastest and least smooth style).
  - **Pyramid** (5 taps, k = -2..2, fac = 0.5, offsets -R..+R): discrete tent weights 0.08333, 0.25, 0.33333, 0.25, 0.08333 (sum 1).
  - **Pyramid Smoother** (7 taps, k = -3..3, fac = 1/3, offsets -R..+R): the Pyramid tent kernel folded with one extra 3-point smoothing kernel [0.25, 0.5, 0.25] and rescaled to support +/-R: weights 0.0625, 0.3125, 0.6875, 0.875, 0.6875, 0.3125, 0.0625 divided by 3 = 0.02083, 0.10417, 0.22917, 0.29167, 0.22917, 0.10417, 0.02083 (sum 1).
  - **Gaussian** (7 taps, k = -3..3, fac = 1/3, offsets -R..+R): sigma = R/2, tap spacing 2*sigma/3, weights exp(-0.5*(2k/3)^2) / 3.69437, i.e. 0.13533, 0.41111, 0.80074, 1.0, 0.80074, 0.41111, 0.13533 divided by 3.69437 (sum 1; sampled support +/-2 sigma, the smoothest style).
- **Edge Mode:** outside-frame samples are handled per axis:
  - **Repeat** (default): edge pixels extend outward (clamped coordinates).
  - **Reflect**: edge pixels mirror back into the image.
  - **Transparent**: taps whose coordinate lies outside [0, width-1] or [0, height-1] contribute zero while the full kernel weight is retained, so borders fade toward transparent/dark.
- **Mix with Original:** `out = mix(filtered, source, clamp(mix_with_original, 0, 100)/100)` on premultiplied RGBA; 0 = fully filtered, 100 = unfiltered original.
- **Alpha:** input and output are premultiplied RGBA. All four channels (R, G, B, A) are blurred with the same kernel; transparent pixels contribute zero. With Repeat/Reflect, opaque regions stay opaque (alpha 1); with Transparent, premultiplied RGB and alpha fade together at the frame border. Mix with Original blends premultiplied RGBA linearly. Final output is clamped to 0..1 and quantized to RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| allow_resizing | bool | false | bool | (Adobe After Effects only) Enables automatic resizing to avoid cropping the edge. Host-only control: NinoCut output dimensions are always "same", so this flag is accepted but has no shader effect. |
| blur_quality | enum | "Gaussian" | Box, Pyramid, Pyramid Smoother, Gaussian | Selects the style of the blur and overall quality: Box (fastest, least smooth), Pyramid (smoother than box, approaching a gaussian), Pyramid Smoother (an extra smoothing pass over Pyramid), Gaussian (smoothest). |
| blur | float | 12 | 0..60 (px) | Overall blur amount in pixels. Effective amount per axis = Blur * Blur X (horizontal) and Blur * Blur Y (vertical), capped at 120 px per axis. |
| blur_x | float | 1 | 0..2 (x) | Horizontal blur scale multiplier applied to Blur. 0 disables horizontal blur; 1 is neutral; 2 doubles the horizontal support. |
| blur_y | float | 1 | 0..2 (x) | Vertical blur scale multiplier applied to Blur. 0 disables vertical blur; 1 is neutral; 2 doubles the vertical support. |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | How samples outside the frame are handled: Transparent (outside contributes zero, edges fade transparent), Repeat (edge pixels extend outward, default), Reflect (edge pixels mirror back into the image). |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered image with the original source: 0 = fully filtered, 100 = original source. Animatable for unfiltered-to-filtered transitions. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Host rendering preference (Default = 16-bit half-float GPU, 16 Bit Float, 32 Bit Float, Disabled = CPU). Host-only control: NinoCut always runs its WASM shader in 32-bit float, so the setting is accepted but does not change output. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| soft_focus | Smooth Gaussian soft focus. | blur_quality=Gaussian, blur=18, blur_x=1, blur_y=1, edge_mode=Repeat, mix=0 |
| fast_box | Fast box blur. | blur_quality=Box, blur=10, blur_x=1, blur_y=1, edge_mode=Repeat, mix=0 |
| pyramid_diffusion | Lens-diffusion Pyramid blur. | blur_quality=Pyramid, blur=24, blur_x=1, blur_y=1, edge_mode=Repeat, mix=0 |
| pyramid_smoother | Extra-smoothed Pyramid. | blur_quality=Pyramid Smoother, blur=20, blur_x=1, blur_y=1, edge_mode=Repeat, mix=0 |
| horizontal_streak | Horizontal-only Box blur. | blur_quality=Box, blur=16, blur_x=2, blur_y=0, edge_mode=Repeat, mix=0 |
| vertical_mist | Narrow horizontal / wide vertical Gaussian. | blur_quality=Gaussian, blur=22, blur_x=0.25, blur_y=1.5, edge_mode=Repeat, mix=0 |
| transparent_soft | Gaussian blur with fading transparent borders. | blur_quality=Gaussian, blur=16, blur_x=1, blur_y=1, edge_mode=Transparent, mix=0 |
| reflect_soft | Mirrored edges blended 35% toward the original. | blur_quality=Gaussian, blur=20, blur_x=1, blur_y=1, edge_mode=Reflect, mix=35 |
| half_mix_box | Box blur half-mixed with the source. | blur_quality=Box, blur=14, blur_x=1, blur_y=1, edge_mode=Repeat, mix=50 |

## Defaults, fidelity notes and NinoCut choices

The official documentation for BCC+ Blur describes the controls, the four Blur Quality styles, the three Edge Modes (Repeat stated as default) and Mix with Original, but does not publish numeric defaults or ranges for Blur, Blur X, Blur Y or Mix with Original, nor the kernel formulas, and explicitly leaves internal operation undocumented. NinoCut's clean-room choices: Blur default 12 px (0..60), Blur X/Y default 1.0 (0..2 multipliers of Blur), Blur Quality default Gaussian (the BCC+ Blur page does not state a default; Gaussian gives the smoothest default look), Edge Mode default Repeat (documented), Mix with Original default 0% (0..100), and the fixed 5/7-tap separable kernels above. **Allow Resizing** is documented as Adobe After Effects only; NinoCut always keeps output dimensions "same", so the control is a host-only no-op. **GPU Rendering** (Default / 16 Bit Float / 32 Bit Float / Disabled) is also a host-only control: NinoCut always evaluates the shader in 32-bit float (rgba32f passes) and the setting does not change output. No color-space conversion is applied; blurring operates on stored premultiplied values.

## Limits and approximations

- At most 7 bilinear taps per axis (5 for Box and Pyramid): 14 tap positions / 56 single-channel bilinear fetches per pixel across both passes (10 positions for Box/Pyramid), constant per-pixel cost independent of Blur amount, suited to the 200M fuel budget.
- Blur is capped at 60 px and Blur X/Y at 2x, so effective per-axis support is at most 120 px. Large amounts relative to a small frame sample the kernel coarsely and rely on edge handling.
- Box uses 5 midpoint samples rather than an exact running-sum box integral; Pyramid Smoother folds the extra smoothing pass into the 1D weights instead of rendering separate passes.
- Transparent edge mode drops taps centered outside the frame (binary tap mask) rather than integrating partial pixel coverage.
