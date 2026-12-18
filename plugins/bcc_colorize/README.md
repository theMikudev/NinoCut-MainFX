# BCC Colorize

NinoCut MainFX effect `com.themikudev.mainfx.bcc_colorize` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Colorize** (catalog `fx-bcc-bcc-color-and-tone-bcc-colorize`, category BCC Color and Tone), implemented only from public documentation and control descriptions. No Boris FX source code, binaries, or presets were used.

## Research basis

Official documentation (https://borisfx.com/documentation/continuum/bcc-colorize/, Continuum 2027 effects list, and the shared Continuum controls notes) states:

- The filter "uses a gradient of up to six colors to tone the image" and all parameters can be animated and linked to other parameters.
- **Input** determines which color channel in the image is used as the source for the toned image; choices are Luma, Red, Green, Blue, Luma Inverse, Red Inverse, Green Inverse, Blue Inverse and Pixel Chooser.
- **Color Preset** gives access to premade color presets through Load and Save in the Color Preset banner.
- **Gradient Color Ramp** (Gradient Group) previews the gradient being created; **Mix with Original** (Gradient Group) blends the source and filtered images.
- Shared Continuum controls: Mocha Mask and Pixel Chooser (restrict the effect to regions), Compare Mode (viewer split-screen), Preserve Alpha, GPU Rendering, and factory/custom presets via the FX Browser.

The official page publishes no formulas, numeric defaults, ranges, or gradient interpolation rule. Everything below marked as a clean-room choice is this plugin's own explicit, documented definition.

## Documented controls and NinoCut mapping

| Documented control | NinoCut implementation |
| --- | --- |
| Input (Luma, Red, Green, Blue, Luma/Red/Green/Blue Inverse, Pixel Chooser) | `input` enum with the same nine options, default `Luma`. |
| Gradient Color Ramp (gradient of up to six colors) | `color_ramp` v3 gradient parameter. v3 gradients accept 2..8 stops, so the documented up-to-six-color ramp is fully covered. |
| Mix with Original | `mix_with_original` float 0..100 (animatable); 0 = full toned result, 100 = original image. |
| Preserve Alpha / alpha handling | `preserve_alpha` bool (default on). When off, gradient stop alpha scales the result alpha. |
| Pixel Chooser / Mocha masking | Optional `pixel_chooser` matte input (role `matte`). Its Rec.709 luminance is the toning source in `Pixel Chooser` input mode and, with `pixel_chooser_matte` on, masks the colorization per pixel. Spline masks, Matte Assist/Refine ML and geometric chooser shapes are host features and are not implemented; supply an external matte instead. |
| Color Preset / FX Browser presets | Manifest `effect.presets` (`--effect-preset`), with eight built-in presets. Custom preset saving is host-side. |
| GPU Rendering (Default / 16 Bit Float / 32 Bit Float / Disabled) | `gpu_rendering` enum accepted for control parity; NinoCut plugins are deterministic RGBA8 WASM, so every option renders identically. |
| Compare Mode (split-screen / side-by-side viewer) | Host viewer feature; not part of the pixel output and not implemented. |
| Parameter linking, Beat Reactor | Host-level features, not implemented. Animatable scalar `mix_with_original` supports NinoCut keyframes; enum/bool/gradient parameters are static in v3. |

## Behavior and formulas

Input is premultiplied RGBA8; the shader works on straight RGB and re-premultiplies the result. One pixel is processed at a time (closed form, no loops).

1. **Straight source**: `src_a = clamp(a, 0, 1)`; `(sr, sg, sb) = clamp((r, g, b) / src_a, 0, 1)` (all 0 when `src_a <= 1e-5`).
2. **Luma (Rec.709)**: `Y(r, g, b) = 0.2126*r + 0.7152*g + 0.0722*b`.
3. **Toning source value v (0..1)** selected by `input`:
   - `Luma` -> `Y(sr, sg, sb)`; `Red` -> `sr`; `Green` -> `sg`; `Blue` -> `sb`.
   - `Luma Inverse` -> `1 - Y(sr, sg, sb)`; `Red Inverse` -> `1 - sr`; `Green Inverse` -> `1 - sg`; `Blue Inverse` -> `1 - sb`.
   - `Pixel Chooser` -> `Y(pc_r, pc_g, pc_b)` where `(pc_r, pc_g, pc_b)` are the un-premultiplied RGB of the optional `pixel_chooser` matte input. If the matte is not supplied the input reads as 0, so `v = 0` (first gradient stop).
4. **Gradient lookup**: `(Gr, Gg, Gb, Ga) = color_ramp(v)`. The ramp is sampled at `v` with the host gradient sampler: piecewise-linear interpolation between consecutive stops, held constant before the first and after the last stop (clamped 0..1).
5. **Effect strength**: `k = clamp(1 - mix_with_original/100, 0, 1)`; when `pixel_chooser_matte` is on, `k = k * Y(pc_r, pc_g, pc_b)` (0 = original, 1 = full colorize in the matte).
6. **Toned straight RGB**: `c = clamp(mix(s, (Gr, Gg, Gb), k), 0, 1)` per channel.
7. **Alpha**: `out_a = src_a` when `preserve_alpha` is on; otherwise `out_a = src_a * clamp(mix(1, Ga, k), 0, 1)`. Fully transparent source pixels always stay transparent.
8. **Output**: premultiplied `rgb = c * out_a`, `a = out_a`, clamped 0..1, RGBA8, same dimensions as the source.

With `mix_with_original = 0`, no matte masking, and the default `Luma` input, the result is a pure gradient map of the source luminance (shadows take the first stop color, highlights the last, midtones the interpolated ramp).

## Alpha

Alpha is preserved by default (`preserve_alpha = true`): RGB is un-premultiplied, toned, and re-premultiplied by the original alpha; transparent pixels remain transparent black. With `preserve_alpha = false`, the alpha of the gradient stop at the mapped position is blended into the output alpha by strength `k`, so gradients with `#rrggbbaa` stops can fade regions toward transparent (see preset `luma_alpha_fade`).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input | enum | "Luma" | Luma, Red, Green, Blue, Luma Inverse, Red Inverse, Green Inverse, Blue Inverse, Pixel Chooser | Source channel used to tone the image: Luma (Rec.709), Red, Green, Blue, their inverses (1 - value), or Pixel Chooser (luminance of the optional pixel_chooser matte input). |
| color_ramp | gradient | [{"position":0,"color":"#05070f"},{"position":0.2,"color":"#12264a"},{"position":0.4,"color":"#1f5f7a"},{"position":0.6,"color":"#8fb3a0"},{"position":0.8,"color":"#e8c98a"},{"position":1,"color":"#fff7e6"}] |  | Color ramp mapped across the selected input value (v3 gradient, 2..8 stops, non-decreasing positions 0..1; the documented up-to-six-color ramp is fully supported). Position 0 is mapped from input value 0, position 1 from value 1. Stop colors may carry alpha (used only when preserve_alpha is off). Default is a clean-room 6-stop ramp: near-black navy -> deep navy -> steel teal -> sage -> warm sand -> warm white. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the toned result back toward the unfiltered source: 0 = full toned result, 100 = original source. Animatable with keyframes. |
| preserve_alpha | bool | true | bool | On: output alpha equals source alpha (gradient stop alpha is ignored). Off: the result alpha is multiplied by the gradient stop alpha at the mapped position (fades toward transparent where stops are transparent). |
| pixel_chooser_matte | bool | false | bool | When on, the luminance of the optional pixel_chooser matte input multiplies the colorization strength per pixel (0 = original, 1 = full effect). Off: the matte is only read when input is "Pixel Chooser". |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility control matching the documented BCC control. No effect on NinoCut WASM rendering, which is deterministic RGBA8; every option renders identically. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| pixel_chooser | matte | no | Optional externally supplied Pixel Chooser matte (RGBA8, premultiplied). Its Rec.709 luminance drives `input = "Pixel Chooser"` and masks colorization when `pixel_chooser_matte` is on. When not supplied it reads as 0. |

## Presets

| Preset | Description |
| --- | --- |
| sepia_classic | Classic warm sepia toning from Rec.709 Luma through a 4-stop brown-to-cream ramp. |
| cyanotype | Blueprint cyanotype: Luma mapped to a dark navy to pale cyan 5-stop ramp. |
| six_color_sunset | Six-color sunset ramp (midnight purple -> plum -> magenta -> coral -> amber -> pale gold) mapped from Luma. |
| copper_duotone | Dark umber to glowing copper and cream 5-stop duotone from Luma. |
| neon_nights | Red channel drives a neon midnight -> violet -> hot magenta -> orange -> yellow 5-stop ramp. |
| blue_inverse_gold | Blue Inverse (1 - Blue) drives a teal to gold split-tone 4-stop ramp. |
| warm_half_mix | Red channel with a 3-stop amber ramp blended 50% back toward the original with Mix with Original. |
| luma_alpha_fade | Preserve Alpha off: Luma mapped to a slate ramp whose highlight stop is transparent (#ffffff00), so highlights fade out in alpha. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): `input = "Luma"`; `color_ramp` = 6-stop ramp `#05070f` (0.0) -> `#12264a` (0.2) -> `#1f5f7a` (0.4) -> `#8fb3a0` (0.6) -> `#e8c98a` (0.8) -> `#fff7e6` (1.0); `mix_with_original = 0`; `preserve_alpha = true`; `pixel_chooser_matte = false`; `gpu_rendering = "Default"`.
- **Ranges** (undocumented officially, chosen here): `mix_with_original` 0..100 percent.
- **Gradient**: the documented "up to six colors" is supported; the v3 `gradient` type allows 2..8 stops with non-decreasing positions in 0..1. Two or more stops at the same position step discontinuously.
- **Color space**: mapping is performed directly on encoded straight RGB values (no linearization or ICC/OCIO conversion), matching RGBA8 input/output.
- **Not implemented**: Mocha spline masks, Matte Assist/Refine ML, geometric/color Pixel Chooser shapes, Compare Mode split-screen viewer, FX Browser preset management, Beat Reactor, parameter linking. Use the optional `pixel_chooser` matte input for external masking.
- **Fidelity**: clean-room approximation of the documented behavior; output is not pixel-identical to Boris FX Continuum.
- **Performance**: single pass, closed form, zero loops. Source channels are read directly; the optional matte uses at most 4 bilinear taps per pixel, so fuel use is negligible against the 200M/frame budget at any resolution (every preset and the default render pass at 64x64). Deterministic and non-temporal.
- **Precision**: RGBA8 output (8-bit per channel); internal math is f32.

## Usage

~~~pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_colorize --effect-preset sepia_classic --session-id <ID> --json

# Custom ramp and 40% mix back toward the original:
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.bcc_colorize `
  --effect-params '{"input":"Red","color_ramp":[{"position":0,"color":"#001428"},{"position":1,"color":"#ffd27f"}],"mix_with_original":40}' `
  --session-id <ID> --json

# Pixel Chooser matte as mask:
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.bcc_colorize --effect-params '{"pixel_chooser_matte":true}' `
  --effect-input pixel_chooser=matte.png --session-id <ID> --json
~~~

## Build

~~~pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_colorize' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_colorize' --json
~~~

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation.