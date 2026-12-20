# BCC+ Depth of Field

NinoCut MainFX effect `com.themikudev.mainfx.bcc_depth_of_field` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Depth of Field** (category BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

Simulates depth of field by isolating and blurring only a portion of the image. The amount of blurring is directly proportional to the luminance of the matte settings, a gradient, or an input image.

### Clean-room model and formulas

1. **Unpremultiply** the RGBA source; alpha is preserved in the output.
2. **Defocus passes** (2 passes, 5 taps each, nearest samples):
   - Pass `dof_h`: horizontal 5-tap Gaussian with taps at `k * BlurX` px (k = -2..2) and weights `exp(-0.5*k*k)`, normalized. Copy early-out when BlurX <= 0.25 or both axes are 0.
   - Pass `dof_v`: vertical 5-tap Gaussian with `BlurY` (or `BlurX` when Blur Gang is on); copy early-out when effective BlurY <= 0.25.
   - Blur is performed on premultiplied RGBA. `Blur X/Y` are 0..100 px and equal the Gaussian sigma spread.
3. **Depth weight** `w` (0 = sharp source, 1 = fully defocused):
   - **Depth = Matte**: extracts Rec.709 luminance `Y`; `d = |Y - Position/100|`; matte `m = 1 - smoothstep(lo, hi, d)` with `lo = max(0, Range/100 - 0.25*Blur/100)` and `hi = Range/100 + 0.04 + 0.50*Blur/100`. Higher Range includes more luminance values. **Invert** returns `1 - m`.
   - **Depth = Grad**: normalized frame coordinates rotated by Angle; the gradient coordinate `t` is Top-to-bottom `v+0.5`, Bottom-to-top `0.5-v`, Left-to-right `u+0.5`, Right-to-left `0.5-u`, Horizontal Strip `2|v|`, Vertical Strip `2|u|`. With `s = Size/100`, the ramp runs from `1-s` to `min(1, 1-s + max(0.06, s))` via smoothstep. Grad **Enable** off = `w = 1` (whole frame defocused).
   - **Depth = Input**: optional `depth` input image sampled nearest and rescaled to the source grid; `w` = its Rec.709 luminance. Without a `depth` input it falls back to the source luminance.
4. **View = Depth**: diagnostic grayscale depth map `RGB = w * alpha`, `A = alpha`.
5. **View = Output**: `out = mix(sourcePremult, defocusedPremult, w)`. Neutral early-outs return the source untouched when both effective blur axes are <= 0.25 px or `w <= 0.0001`.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha / Pixel Chooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Depth | Output = selective blur; Depth = diagnostic depth map. |
| depth_source | enum | "Matte" | Matte, Grad, Input | Source of the depth weight (labelled "Depth" in the docs). |
| grad_enable | bool | true | bool | Enables the gradient depth source. |
| grad_type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction. |
| grad_size | float | 50 | 0..100 percent | Gradient transition size. |
| grad_angle | float | 0 | -180..180 degrees | Gradient rotation. |
| matte_position | float | 50 | 0..100 percent | Center luminance of the matte band. |
| matte_range | float | 50 | 0..100 percent | Half-width of the selected luminance band. |
| matte_blur | float | 10 | 0..100 percent | Softens the matte band edge. |
| matte_invert | bool | false | bool | Inverts the matte. |
| blur_x | float | 25 | 0..100 px | Horizontal defocus spread (Gaussian sigma). |
| blur_y | float | 25 | 0..100 px | Vertical defocus spread (linked to Blur X when Blur Gang is on). |
| blur_gang | bool | true | bool | Links Blur Y to Blur X. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC preference; no output difference in NinoCut WASM. |

### Optional input

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| depth | matte | false | Depth map image for Depth = Input; nearest sampled, rescaled to source dimensions; falls back to source luminance when absent. |

## Presets

`portrait_shallow`, `soft_background`, `gradient_tilt`, `anamorphic_bokeh`, `strip_defocus`, `deep_focus`, `depth_map_view`.

## Defaults, fidelity notes, limits and fuel

The official documentation lists the controls and modes but publishes no numeric defaults, ranges or internal math. All numeric defaults, the 5-tap sigma-spread Gaussian defocus, the luminance-band matte window, the strip gradient interpretation and the Depth-map polarity are clean-room choices. `matte_blur` softens the ramp width instead of performing an extra spatial blur pass (documented approximation).

Performance: 2 passes of 5 nearest source taps (premultiplied, Gaussian weighted) plus the final shader which reads the vertical pass once and the source at most once (zero-loop copy early-outs in both passes and identity early-outs in the shader). No spatial loops in the final shader. Fuel is well inside the SDK 1.8.0 budget (200,000,000 base + 1024 per source pixel, capped at 2,000,000,000).
