# BCC+ Net

NinoCut MainFX effect `com.themikudev.mainfx.bcc_net` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC+ Net** (category BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

Part of BCC Optical Diffusion, BCC+ Net softens and minimizes facial imperfections while retaining image clarity; it is well suited to portraits and people photography. A blurred "net" diffusion layer is mixed into the original by Opacity, then the Color Correct group grades the diffused image and Mix with Original blends back to the source.

### Clean-room model and formulas

1. **Unpremultiply** the RGBA source; alpha is preserved in the output.
2. **Diffusion passes** (2 passes, 5 taps each, nearest samples):
   - `net_h`: horizontal 5-tap Gaussian on premultiplied RGBA with taps at `k*BlurX` px (k = -2..2) and weights `exp(-0.5k^2)`, normalized. Copy early-out when Opacity = 0, BlurX <= 0.25 px, or both axes are 0.
   - `net_v`: vertical 5-tap Gaussian with `BlurY` (or `BlurX` when Blur Gang is on). Copy early-out when effective BlurY <= 0.25 px or both axes are 0.
3. **Diffusion mix**: un-premultiply the `net_v` result to straight color and blend `diffused = mix(source, blurred, Opacity/100)`.
4. **Color Correct Group**: hue rotation around Rec.709 luma; saturation scale `1 + v/100`; brightness offset `v/100`; contrast gain `1 + v/100` around 0.5; gamma exponent `2^(-v/100)` (positive lightens midtones); temperature (+ cools/bluer, - warms/redder) per-channel gain (1-0.25t, 1+0.04t, 1+0.25t); Cyan/Magenta adds ±0.18 to R/B and ∓0.18 to G; Red/Green/Blue add 0.25*v to that channel. Values clamp to 0..1 after grading.
5. **Mix with Original**: `final = mix(graded, source, Mix/100)`; 100 = original source.
6. **Premultiply** by preserved source alpha and clamp to RGBA8.
7. **Neutral early-outs** (final shader): Mix >= 100, or Opacity = 0 with a neutral Color Correct group, or both blur axes <= 0.25 px with a neutral Color Correct group, return the source untouched.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha / Pixel Chooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_x | float | 18 | 0..100 px | Horizontal diffusion spread (Gaussian sigma). |
| blur_y | float | 18 | 0..100 px | Vertical diffusion spread (linked to Blur X when Blur Gang is on). |
| blur_gang | bool | true | bool | Links Blur Y to Blur X. |
| opacity | float | 50 | 0..100 percent | Amount of diffusion mixed into the original image. |
| hue | float | 0 | -180..180 degrees | Hue rotation. |
| saturation | float | 0 | -100..100 percent | Saturation scale. |
| brightness | float | 0 | -100..100 percent | Additive brightness. |
| contrast | float | 0 | -100..100 percent | Contrast around 0.5. |
| gamma | float | 0 | -100..100 percent | Gamma (positive lightens). |
| temperature | float | 0 | -100..100 percent | + cooler/bluer, - warmer/redder. |
| cyan_magenta | float | 0 | -100..100 percent | + magenta, - cyan. |
| red | float | 0 | -100..100 percent | Red offset. |
| green | float | 0 | -100..100 percent | Green offset. |
| blue | float | 0 | -100..100 percent | Blue offset. |
| mix_with_original | float | 0 | 0..100 percent | 0 = full effect, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC preference; no output difference in NinoCut WASM. |

No extra inputs are declared.

## Presets

`soft_portrait`, `classic_net`, `dreamy_soft`, `anamorphic_net`, `crisp_glow`, `matte_fade`.

## Defaults, fidelity notes, limits and fuel

The official documentation lists the controls and groups (Effect controls + Color Correct Group) but publishes no numeric defaults, ranges or internal math. All numeric defaults, the 5-tap sigma-spread Gaussian kernel, the order of operations (diffusion mix then Color Correct then Mix with Original) and the Color Correct formulas are clean-room choices.

Performance: 2 passes of 5 nearest taps each plus a final shader reading the vertical pass once and the source at most once. Early-outs: copy passes when a sigma <= 0.25 px, both axes 0, or Opacity 0; identity in the final shader when Mix = 100 or the effect is neutral. Fuel stays well inside the SDK 1.8.0 budget (200,000,000 base + 1024 per source pixel, capped at 2,000,000,000) for all normal frame sizes.
