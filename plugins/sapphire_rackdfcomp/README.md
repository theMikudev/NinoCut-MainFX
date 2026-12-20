# RackDfComp

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_rackdfcomp` (clean-room remake of Boris FX Sapphire 2027 **RackDfComp**, `S_RackDfComp`, category Blur+Sharpen). Output is `rgba8`, same dimensions, premultiplied RGBA.

RackDfComp composites the **Foreground** (the current layer/source) over an optional **Background**, with an optional **Middle** layer in between, while defocusing each layer by its own amount using one shared circle-of-confusion kernel. Optional **Matte** and **Mid_Matte** inputs supply layer opacities.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| background | background | no | Clip composited under the Foreground, defocused by Defocus Background. Missing = transparent black. |
| matte | matte | no | Foreground opacity matte (Alpha default / Luma, Invert Matte). Missing = Foreground alpha. |
| middle | image | no | Clip composited between Foreground and Background, defocused by Defocus Middle. |
| mid_matte | matte | no | Opacity matte for Middle. Missing = Middle alpha. |

## Clean-room defocus and composite math

- **Kernel** (shared by all layers): 9 taps — one center tap of weight `wc = clamp(0.25 + 0.2*Bokeh, 0.02, 0.45)` and 8 boundary taps at 45-degree steps (`(1,0), (0.707,0.707), (0,1), ...`) each of weight `wr = (1-wc)/8`. For a layer with radius `R = Defocus * 0.5 * min(width, height)`, tap `k` samples at `(x + cos(k*45° - Rotate)*R*iris(angle), y + sin(k*45° - Rotate)*R*iris(angle)*RelHeight)` using nearest-neighbor reads; `iris` is 1 for Circle or the polygon radius `cos(pi/sides)/cos(mod(a+pi/sides, 2pi/sides)-pi/sides)` blended by Roundness (0..1 rounder, <0 star pinch, >1 flower pinch, min 0.15). With Defocus = 0 only the center tap with weight 1 is taken (identity for that layer).
- **Lens Noise**: when > 0, each boundary weight is multiplied by `max(0, 1 + 0.8*Lens Noise*(noise2(...) - 0.5))` at the tap position.
- **Layer opacity / Comp Premult**: the Foreground uses the optional Matte input (alpha or luma; inverted if Invert Matte) or its own alpha; with Comp Premult on, stored Foreground RGB is un-premultiplied by its stored alpha before convolution, then matted by the layer matte. All layers are un-premultiplied, convolved as (matte × straight color) with Use Gamma, and re-premultiplied by 1/Use Gamma; mattes are convolved with Matte Gamma.
- **Highlights**: when Boost Highlights > 0, a tap whose luma exceeds Hilight Threshold is scaled by `1 + Boost*(luma - threshold)` before gamma.
- **Composite**: `out = Foreground over (Middle over Background)` in premultiplied space: `C = Cf + (1 - Af) * (Cm + (1 - Am) * Cb)`, `A = clamped`. All Opaque forces every layer matte to 1 (straight over, output alpha 1). As Premult shares the Normal premultiplied pipeline.
- **Edge Mode / Soft Borders**: out-of-frame taps are zero (Transparent / Soft Borders), wrapped (Repeat) or mirrored (Reflect, default).
- **Show Shape**: draws a grayscale iris preview (alpha 1) using the largest of the three Defocus amounts for sizing.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| defocus_foreground | float | 0.088 | 0..2 | Defocus amount for Foreground (and its matte). |
| defocus_background | float | 0 | 0..2 | Defocus amount for Background. |
| defocus_middle | float | 0 | 0..2 | Defocus amount for Middle (and its matte). |
| rel_height | float | 1 | 0.01..8 | Vertical iris scaling. |
| shape | enum | Circle | Circle, 3 sides .. 8 sides | Iris shape. |
| show_shape | bool | false | bool | Iris preview instead of composited image. |
| roundness | float | 0 | -4..4 | Polygon roundness / star / flower shaping. |
| rotate | float | 0 | -360..360 deg | Iris rotation. |
| bokeh | float | 0 | -1..1 | Center weight (negative = ring defocus). |
| lens_noise | float | 0 | 0..4 | Noise on iris-boundary weights (0 = no noise sampling). |
| noise_freq | float | 40 | 0.01..200 | Lens noise frequency. |
| noise_freq_rel_x | float | 1 | 0.01..16 | Relative horizontal noise frequency. |
| noise_seed | float | 0.123 | 0..100 | Lens noise seed. |
| use_gamma | float | 1 | 0.1..4 | Gamma around color convolution. |
| matte_gamma | float | 1 | 0.1..4 | Gamma around matte convolution. |
| boost_highlights | float | 0 | 0..4 | Highlight boost amount. |
| hilight_threshold | float | 0.9 | 0..2 | Luma threshold for highlight boost. |
| comp_premult | bool | true | bool | Un-premultiply Foreground RGB before convolution. |
| matte_use | enum | Alpha | Luma, Alpha | Channel used for Matte / Mid_Matte inputs. |
| invert_matte | bool | false | bool | Invert provided mattes. |
| edge_mode | enum | Reflect | Transparent, Repeat, Reflect | Out-of-frame tap handling. |
| soft_borders | bool | false | bool | Force transparent out-of-frame taps. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity model. |
| show_fg_defocus / show_bg_defocus | bool | true / true | bool | UI widget toggles, parity only. |

## Presets

| Preset | Description |
| --- | --- |
| default_fg_defocus | 0.088 circular Foreground defocus. |
| bg_defocus_comp | Sharp Foreground over defocused Background. |
| both_defocus | Hexagonal round iris on both layers with bokeh +0.2. |
| hex_iris_comp | Hexagonal bokeh, gamma 1.8, highlight boost. |
| ring_bokeh | Ring-like dark-center bokeh. |
| middle_layer | Three-layer composite with defocused Middle. |
| star_iris | Star-pinched 5-sided iris with lens noise. |
| shape_preview | Grayscale iris preview. |

## Clean-room approximations and fuel

- The 5-tap (center + 4 ring) kernel is a fixed-direction quadrature of the documented circle-of-confusion convolution (no per-pixel iris scan or chroma distortion/color fringing parameters, which RackDfComp does not document); narrow polygon shapes are approximated by evaluating the iris radius at the 8 boundary directions.
- Matte defocus applies Matte Gamma to the matte during convolution; with Gamma 1 it is a plain weighted average.
- As Premult uses the same premultiplied pipeline as Normal (output remains premultiplied, RGB clamped ≤ alpha).
- Blur Mocha / Mocha parameters and Show Fg/Bg Defocus toggles are not part of this compact build; Show Fg/Bg Defocus are parity-only.
- Fuel: single shader. Foreground always uses 1 tap when Defocus Foreground = 0, otherwise 9 taps; Background uses 1 or 9 taps only when connected; Middle uses 1 or 9 taps only when connected; each active Lens Noise tap adds one noise2 sample. Identity early-out when only the Foreground exists and Defocus Foreground = 0. Deterministic work per pixel, no loops besides the 8-iteration boundary-tap loops of active layers.

- Fuel note: ring kernel reduced from 8 ring taps (9-tap total) to 4 ring taps (5-tap total, angles every 90° with weights (1-wc)/4); fixes fuel exhaustion for hex_iris_comp, ring_bokeh, middle_layer and star_iris at 64x64 on CLI 1.8.0.
