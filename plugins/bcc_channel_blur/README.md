# BCC+ Channel Blur

NinoCut MainFX effect `com.themikudev.mainfx.bcc_channel_blur` (catalog `fx-bcc-bcc-blur-bcc-channel-blur`). Clean-room 1:1 remake of the documented **Boris FX Continuum 2027 -> BCC Blur -> BCC+ Channel Blur** filter, written only from public research notes (`research/parts/third_continuum.md`, `research/docs/bcc/bcc-plus-channel-blur.md`, `research/docs/shared_bcc.md`); no vendor source code was used.

The filter blurs an image with independent control of the blur amount over each RGBA channel in the filtered source. Documented Effect Controls: Allow Resizing (AE only), Blur Quality (Box, Pyramid, Pyramid Smoother, Gaussian), Blur, Blur X, Blur Y, Blur Red, Blur Green, Blur Blue, Blur Alpha, Edge Mode (Transparent, Repeat, Reflect), Mix with Original, GPU Rendering.

## Clean-room notes

The public documentation lists the controls and describes them qualitatively, states that **Pyramid** is the default Blur Quality, and gives no formulas, slider ranges or numeric defaults. This implementation uses the deterministic model below; ranges, numeric defaults, kernel weights, variance normalization and edge rules are explicit NinoCut clean-room choices.

Host-only / shared Continuum features are not part of the shader: **Allow Resizing** (After Effects automatic layer resize) and **GPU Rendering** (Default / 16 Bit Float / 32 Bit Float / Disabled) are accepted as manifest parameters for control parity, but NinoCut output dimensions are always `same` and the shader always runs in 32-bit float, so they do not change output. Mocha masks/tracking, Pixel Chooser, Compare Mode, Beat Reactor, FX Editor preset management and host audio are host tools outside a sandboxed WASM effect; an optional `matte` input gated by `use_matte` is provided as a simplified Pixel Chooser stand-in.

## Formula (explicit NinoCut definition)

Input, pass buffers and output are premultiplied RGBA.

- **Master amount:** `B = clamp(blur, 0, 60)` px.
- **Per-channel, per-axis sigma (px):**
  `sigma_x(c) = min(B * clamp(blur_x, 0, 2) * clamp(blur_c, 0, 2), 240)`
  `sigma_y(c) = min(B * clamp(blur_y, 0, 2) * clamp(blur_c, 0, 2), 240)`
  where `blur_c` is `blur_red`, `blur_green`, `blur_blue` or `blur_alpha`. If a channel's sigma is `<= 0.001` on an axis, that channel is passed through unblurred on that axis (zero extra taps).
- **Separable passes:** `blur_h` (rgba32f) blurs horizontally at `y`; `blur_v` (rgba32f) blurs vertically from `blur_h`. Each channel is convolved independently with a 1D kernel sampled by bilinear filtering. All four kernels sum to 1 and are variance-matched so their standard deviation equals sigma:
  - **Box** (3 taps, k = -1, 0, 1): offsets `k * 1.2247449 * sigma`, weights `1/3, 1/3, 1/3` (variance = (2/3) * (1.2247449 * sigma)^2 = sigma^2). Uniform 3-point quadrature of a box; least smooth.
  - **Pyramid** (default; 3 taps, k = -1, 0, 1): offsets `k * 1.4142136 * sigma`, weights `1/4, 1/2, 1/4` (variance = (1/2) * (1.4142136 * sigma)^2 = sigma^2). Discrete tent kernel.
  - **Pyramid Smoother** (5 taps, k = -2..2): offsets `k * sigma`, weights `1/16, 4/16, 6/16, 4/16, 1/16` (variance = sigma^2). Quadratic B-spline: a pyramid tent folded with one extra smoothing step.
  - **Gaussian** (5 taps, k = -2..2): offsets `k * 1.040138 * sigma`, weights `exp(-0.5 k^2) / 2.4837319` = `0.0544887, 0.2442013, 0.4026199, 0.2442013, 0.0544887` (variance = 0.9243126 * (1.040138 * sigma)^2 = sigma^2). Smoothest.
- **Loop cap:** each pass runs one fixed loop over k = -2..2 (5 iterations), skipping |k| = 2 for Box/Pyramid. Worst case is 5 taps x 4 channels x 2 passes = 40 bilinear samples per pixel; the default Pyramid has 3 x 4 x 2 = 24.
- **Edge Mode** (checked per pass on the axis being blurred, valid coordinate range `[0, width-1]` or `[0, height-1]`):
  - **Repeat** (default): edge pixels extend outward; out-of-range samples clamp to the edge (wrap 0).
  - **Reflect**: edge pixels mirror back into the image (mirror wrap 2).
  - **Transparent**: taps whose coordinate lies outside the frame contribute zero while their kernel weight is retained, so borders fade toward transparent (premultiplied zero).
- **Mix with Original:** `m = clamp(mix_with_original, 0, 100) / 100`; `E = mix(filtered, source, m)` on premultiplied RGBA (0 = fully filtered, 100 = original source).
- **Matte (optional):** when `use_matte` is true, `mask = clamp(luma709(straight matte RGB) * matte_alpha, 0, 1)` (Rec.709 coefficients 0.2126, 0.7152, 0.0722) is sampled nearest at (x, y) from the `matte` input, and output becomes `mix(source, E, mask)` (white = full effect, black = original). Without a supplied matte the matte reads zero and the output equals the source.
- **Output:** RGBA8, each channel clamped 0..1.

## Alpha behavior

Alpha is blurred independently with its own sigma (`blur_alpha`). With Repeat or Reflect, opaque regions stay opaque; with Transparent, blurred channels lose kernel weight at the borders so premultiplied RGB and alpha fade together toward transparent. A channel with sigma 0 (for example `blur_alpha = 0`) is passed through unblurred and keeps its original alpha. Because channels are independent by design, channels (including alpha) can separate at edges, which is the effect's purpose.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| allow_resizing | bool | false | bool | (Adobe After Effects only) Enables automatic resizing to avoid cropping the edge. Host-only control: NinoCut output dimensions are always "same", so this flag is accepted but has no shader effect. |
| blur_quality | enum | "Pyramid" | Box, Pyramid, Pyramid Smoother, Gaussian | Selects the style of the blur and overall quality: Box (fastest, least smooth), Pyramid (default; tent kernel, smoother than box), Pyramid Smoother (extra smoothing over Pyramid, 5-tap quadratic B-spline), Gaussian (smoothest, 5-tap Gaussian). |
| blur | float | 10 | 0..60 (px) | Main blur amount: per-channel, per-axis Gaussian-equivalent sigma in pixels before the axis and channel multipliers. Default 10 px (NinoCut clean-room default; not documented by the vendor). |
| blur_x | float | 1 | 0..2 (x) | Horizontal blur multiplier applied to Blur. 0 disables horizontal blur; 1 is neutral; 2 doubles horizontal sigma. |
| blur_y | float | 1 | 0..2 (x) | Vertical blur multiplier applied to Blur. 0 disables vertical blur; 1 is neutral; 2 doubles vertical sigma. |
| blur_red | float | 1 | 0..2 (x) | Red-channel blur multiplier. Effective red sigma = Blur * axis multiplier * Blur Red (0 = red unblurred, 1 = neutral, 2 = double). |
| blur_green | float | 1 | 0..2 (x) | Green-channel blur multiplier. Effective green sigma = Blur * axis multiplier * Blur Green (0 = green unblurred, 1 = neutral, 2 = double). |
| blur_blue | float | 1 | 0..2 (x) | Blue-channel blur multiplier. Effective blue sigma = Blur * axis multiplier * Blur Blue (0 = blue unblurred, 1 = neutral, 2 = double). |
| blur_alpha | float | 1 | 0..2 (x) | Alpha-channel blur multiplier. Effective alpha sigma = Blur * axis multiplier * Blur Alpha (0 = alpha unblurred, 1 = neutral, 2 = double). |
| edge_mode | enum | "Repeat" | Transparent, Repeat, Reflect | How samples outside the frame are handled: Transparent (outside taps contribute zero, borders fade transparent), Repeat (edge pixels extend outward; default), Reflect (edge pixels mirror back into the image). |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered image with the original source: 0 = fully filtered, 100 = original source. Animatable for unfiltered-to-filtered transitions. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Host rendering preference (Default = 16-bit half-float GPU, 16 Bit Float, 32 Bit Float, Disabled = CPU). Host-only control: NinoCut always runs its WASM shader in 32-bit float, so the setting is accepted but does not change output. |
| use_matte | bool | false | bool | When enabled, restricts the effect with the optional matte input (white = full effect, black = original) as a simplified stand-in for Pixel Chooser masking. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional restriction matte sampled nearest when `use_matte` is enabled; white = full effect, black = original. RGBA8 premultiplied. |

## Presets

| Preset | Description |
| --- | --- |
| `soft_pyramid` | Default-style Pyramid blur at 8 px sigma, repeated edges. |
| `fast_box` | Fast Box style at 8 px sigma with all four channels blurred equally. |
| `smooth_pyramid` | Pyramid Smoother (5-tap quadratic B-spline) at 12 px sigma. |
| `gaussian_soft` | Gaussian style (5-tap variance-matched) at 12 px sigma. |
| `red_blur_only` | Only the red channel is blurred (16 px sigma, 2x multiplier); green, blue and alpha stay sharp. |
| `chroma_cyan_blur` | Green and blue blurred at 15 px sigma while red and alpha remain sharp. |
| `horizontal_streak` | Horizontal-only Box streak: Blur 14, Blur X 2, Blur Y 0. |
| `transparent_edges` | Gaussian blur at 12 px with Transparent edge mode so frame borders fade to transparent. |
| `reflect_mix` | Pyramid blur at 14 px with mirrored Reflect edges, mixed 35% back toward the original. |
| `half_mix_box` | Box blur at 10 px blended 50% with the original source. |

## Limits and approximations

- **Fixed tapped kernels:** Box/Pyramid use 3 taps and Pyramid Smoother/Gaussian use 5 taps. At large sigma the kernels become sparse point-spreads and can show ghosting; sigma is capped at 240 px per axis (Blur 60 x axis multiplier 2 x channel multiplier 2). Blur Quality does not run extra pyramid/gaussian iterations.
- **Transparent edge rule:** only tap centers are tested against the frame; a tap centered outside contributes zero even if its bilinear footprint overlaps the border pixel (0.5 px approximation).
- **Unblurred channels:** channels with sigma <= 0.001 bypass the kernel and are not affected by Edge Mode.
- **Host controls:** Allow Resizing, GPU Rendering, Mocha/Pixel Chooser masking and tracking, Compare Mode, Beat Reactor and FX Editor presets are host-side features not reproduced; the optional matte input is a simplified stand-in for Pixel Chooser restriction.
- **Determinism/cost:** stateless per frame, no temporal inputs, no loops beyond the capped 5-iteration kernel; worst case 40 bilinear taps/pixel (24 for default).
