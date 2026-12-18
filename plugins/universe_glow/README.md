# Glow

NinoCut MainFX clean-room remake of **Universe — Glow** (Maxon / Red Giant Universe, category Blurs and Glows, catalog `fx-rg-universe-glow`, plugin id `com.themikudev.mainfx.universe_glow`).

Universe Glow applies a diffused luminance bloom that softens the bright parts of an image; it can isolate one channel/color to drive the glow, tint outer and inner glow colors, add multi-pass RGB aberration and static-like noise, constrain the glow with a parametric mask, and finish with RGB displacement. This implementation is written from the public research notes only (no source code); the notes name the controls but do not publish formulas, numeric defaults or ranges, so all defaults, ranges and formulas below are honest clean-room choices.

## Algorithm

1. **Glow source** (`glow_prep`, rgba32f): unpremultiply source RGB. Drive value `v` per **Input Channel**:
   - Red/Green/Blue/Alpha: straight channel value (`Alpha` = alpha);
   - **RGBA** (default): `luma * alpha` (Rec.709 luma `0.2126 R + 0.7152 G + 0.0722 B`, RGB and alpha combined);
   - Lightness: `(max(R,G,B) + min(R,G,B)) / 2`;
   - Luminance: Rec.709 luma.
   Threshold gate: with `t = threshold/100` and soft half-width `s = threshold_softness/100 * 0.5`, `lo = max(t - s, 0)`, `hi = min(t + s, 1)`; `gate = smoothstep(lo, hi, v)` (hard step at `t` when `hi - lo <= 0.0001`). Prep RGB = straight RGB * alpha * gate, alpha 0.
2. **Horizontal blur** (`glow_h`, rgba32f): normalized separable p-norm kernel along x with spread `sigma_x = size * 0.5 * width` px and exponent `p = 2.6 - 1.4 * falloff/100` (Legacy quality forces `p = 2`). For tap index `k` in `[-half, +half]`, `u = k/half`, offset `= 2u * sigma_x`, weight `= exp(-0.5 * |2u|^p)`; weights are normalized by their sum and sampled with bilinear filtering, clamp addressing (frame edges extend).
3. **Vertical blur** (`glow_v`, rgba32f): same kernel along y with `sigma_y = size * 0.5 * height`. Blur output is RGB only (alpha 0).
4. **Aberration** (shader): `passes = clamp(round(aberration_passes), 1, 8)` instances `j = 0..passes-1`, each with fraction `f = (j+1)/passes` and displacement `d = (aberration_x, aberration_y)` px. Channel offsets: red `+d * red_scale * f`, green `-0.5 * d * green_scale * f`, blue `-d * blue_scale * f`; each channel samples `glow_v` with bilinear filtering. Instance weights: **None** `1`, **Linear** `1 - 0.85 f`, **Smooth** `mix(0.15, 1, 1 - smoothstep(0, 1, f))`; the weighted sum is divided by the weight sum. With one pass (`f = 1`) the offsets are applied at full strength.
5. **Chromatic finish**: aberration layers are saturated around their luma by `chromatic_saturation` (`mix(luma, rgb, k)`) and multiplied by `aberration_tint`; clamped to 0..1. Gamma: each glow channel `= pow(c, 1/gamma)`.
6. **Color**: overall saturation `mix(luma, rgb, saturation)`. Additive Color 1/2 tint: interior factor `m = smoothstep(0, 1, clamp(max(r,g,b) * 2, 0, 1))`; color `C = mix(Color 1, Color 2, m)` (dim outer glow uses Color 1, bright interior uses Color 2); `glow += (color_strength/100) * C * luma(glow)`.
7. **Noise**: when `noise > 0`, add `(hash3(x*0.731+17.3, y*0.917+31.7, 5.5) - 0.5) * noise/100 * 0.9 * luma(glow)` to all three glow channels (fixed, static-like pattern).
8. **Intensity**: glow RGB `*= intensity`, clamped 0..1. If `size <= 0.0001` the glow is gated to exactly 0 (Size 0 or Intensity 0 = no glow).
9. **Mask** (optional, `use_mask`): center `mask_position * (width, height)` in pixels; half-sizes `hw = mask_width/2`, `hh = mask_height/2` (`hh = hw` when `link_width_height`); rotate the pixel offset by `-mask_rotation`. Ellipse: signed field `(1 - sqrt((lx/hw)^2 + (ly/hh)^2)) * min(hw, hh)`; Rectangle: `min(hw - |lx|, hh - |ly|)`. Feather width `fw = feather_mask/100 * min(hw, hh)`; `mask = smoothstep(0, fw, field)` (hard `step(0, field)` when `fw <= 0.0001`). `invert_mask` gives `1 - mask`. With `show_masked_area` enabled (and `use_mask`), the output is the grayscale mask with alpha 1.
10. **Composite** (premultiplied RGBA): `go = glow_opacity/100 * mask`, `so = source_opacity/100`, glow layer `= glow RGB * go`, `ga = max(glow layer RGB)`, source alpha `sa = alpha * so`, out alpha `= sa + ga * (1 - sa)`, out RGB `= clamp(source RGB * so + glow layer RGB, 0, out alpha)`. With `source_opacity = 0` only the glow remains; alpha is preserved by the default (glow on transparent pixels only adds alpha where glow exists).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input_channel | enum | "RGBA" | Red, Green, Blue, Alpha, RGBA, Lightness, Luminance | Image information that drives the glow: Red/Green/Blue/Alpha, RGBA (premultiplied luminance), Lightness (midpoint of max/min RGB) or Luminance (Rec.709). |
| threshold | float | 50 | 0..100 (%) | Brightness level above which areas feed the glow (0 = almost everything, 100 = highlights only). |
| threshold_softness | float | 25 | 0..100 (%) | Feathers the threshold boundary (soft half-width = softness/100 * 0.5 in drive units). |
| size | float | 25 | 0..100 (pixels (spread)) | Reach of the glow (spread sigma = size * 0.5 px). Size 0 or Intensity 0 produces no glow. |
| intensity | float | 1 | 0..5 (x) | Brightness multiplier for the glow. |
| falloff | float | 50 | 0..100 | Shape of the decay away from the source; higher values decay faster (kernel exponent p = 2.6 - 1.4 * falloff/100). |
| width | float | 1 | 0..4 (x) | Horizontal glow size multiplier. |
| height | float | 1 | 0..4 (x) | Vertical glow size multiplier. |
| gamma | float | 1 | 0.1..4 | Gamma of the glow: > 1 brightens light areas, < 1 constrains the glow (exponent 1/gamma). |
| saturation | float | 1 | 0..3 | Glow color saturation (0 = grayscale, 1 = original, > 1 = boosted). |
| color_1 | color | "#ffffff" | color | Outer-edge glow color for additive Color Strength tinting. |
| color_2 | color | "#ffffff" | color | Interior glow color for additive Color Strength tinting. |
| color_strength | float | 0 | 0..100 (%) | Strength of additive Color 1 / Color 2 tinting (0 = original glow coloring). |
| aberration_falloff | enum | "Smooth" | None, Linear, Smooth | How later aberration passes fade: None equal brightness, Linear or Smooth graduated weights (normalized). |
| aberration_x | float | 0 | -64..64 (pixels) | Horizontal RGB channel displacement. |
| aberration_y | float | 0 | -64..64 (pixels) | Vertical RGB channel displacement. |
| red_scale | float | 1 | 0..4 (x) | Scales the red channel displacement (+d * red_scale). |
| green_scale | float | 1 | 0..4 (x) | Scales the green channel displacement (-0.5 * d * green_scale). |
| blue_scale | float | 1 | 0..4 (x) | Scales the blue channel displacement (-d * blue_scale). |
| chromatic_saturation | float | 1 | 0..3 | Saturation of the displaced aberration layers around their luminance. |
| aberration_tint | color | "#ffffff" | color | Multiplicative RGB tint for the aberration layers (white = neutral). |
| aberration_passes | int | 1 | 1..8 | Number of aberration instances rendered (1..8, capped for fuel safety). |
| use_mask | bool | false | bool | Constrains the glow to the parametric mask shape. |
| show_masked_area | bool | false | bool | Outputs the mask matte as grayscale (Use Mask must be enabled). |
| mask_shape | enum | "Ellipse" | Ellipse, Rectangle | Ellipse/circle or rectangle mask. |
| mask_position | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Mask center in normalized layer coordinates. |
| mask_width | float | 600 | 1..4096 (pixels) | Mask horizontal dimension. |
| mask_height | float | 400 | 1..4096 (pixels) | Mask vertical dimension. |
| link_width_height | bool | false | bool | When enabled, Mask Height follows Mask Width. |
| mask_rotation | float | 0 | -180..180 (degrees) | Rotation of the mask shape. |
| feather_mask | float | 0 | 0..100 (%) | Edge softness as a percentage of half the smaller mask dimension (0 = sharp edge). |
| invert_mask | bool | false | bool | Applies the glow outside the mask shape instead of inside. |
| noise | float | 0 | 0..100 (%) | Amount of deterministic static-like noise added inside the glow. |
| glow_opacity | float | 100 | 0..100 (%) | Visibility of the glow layer. |
| source_opacity | float | 100 | 0..100 (%) | Visibility of the underlying source (0 shows only the glow). |
| quality | enum | "Production" | Draft, Production, Extreme, Legacy | Glow kernel sampling: Draft 3 taps/axis, Production 5, Extreme 7, Legacy 5-tap Gaussian (p = 2). |

## Presets
| Preset | Description |
| --- | --- |
| default_glow | Default diffused luminous bloom. |
| green_tint | Luminous bloom with an additive green Color 1/2 tint. |
| vertical_spectrum | Tall vertical streak bloom with blue-to-magenta tint and smooth rainbow aberration. |
| chromatic_streaks | Wide anamorphic-style glow driven by Luminance with linear-falloff RGB aberration passes and light noise. |
| masked_spotlight | Warm glow constrained to a feathered elliptical mask in the frame center. |
| soft_diffusion | Fast Draft-quality soft diffusion with low threshold, soft feather and reduced source opacity. |

## Alpha, color and approximations
All color math runs on straight (unpremultiplied) RGB and is re-premultiplied for output. The glow is generated from premultiplied source color (RGB * alpha), so transparent regions emit no glow. Intermediate passes are rgba32f; output is rgba8.

Clean-room approximations vs. the documented product: numeric defaults/ranges are chosen here (the public docs give no numbers); blur is a separable p-norm kernel rather than an undocumented GPU kernel; Falloff shapes the kernel exponent; Color 1/2 tinting is additive with intensity as the outer/interior selector; aberration passes are capped at 8; anchor layout of per-channel aberration is red +d, green -0.5d, blue -d; noise is a fixed deterministic hash; Quality selects kernel sampling density (Draft 3, Production 5, Extreme 7 taps/axis; Legacy 5-tap Gaussian `p = 2`); Show Masked Area outputs the mask; internal opacity defaults follow the documented 100.

## Limits and fuel
- Passes: 3 rgba32f passes + final shader (limit 8).
- Typical bilinear taps per pixel (Production, 1 aberration pass): 5 taps x 3 channels x 2 blur axes = 30, plus 1 source sample and 3 pass samples in the shader. Draft uses 3 taps/axis (18); Extreme uses 7 taps/axis (42). Aberration adds 3 samples per pass (capped at 8 passes = 24). All loops are statically bounded; cost stays inside the NinoCut 200M fuel/frame budget at 64x64 for every preset.
- No extra inputs, internal buffers, or third-party assets.

## Build
Build.exe --dir plugins\universe_glow --check --json ; Build.exe --dir plugins\universe_glow --json
License MIT. Clean-room NinoCut DSL v3 implementation from public research notes (catalog `fx-rg-universe-glow`, Maxon/Red Giant Universe — Glow).
