# BCC Misalignment

NinoCut MainFX effect `com.themikudev.mainfx.bcc_misalignment` (category BCC Stylize, clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Misalignment** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The public documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC Misalignment mimics misaligned RGB color channels by shifting Red, Green and Blue independently along X/Y offsets, scaling each channel by its Intensity, choosing Single Channel or Composite alpha and optionally blending the shifted result with the original through Apply Mode/Apply Mix.

## Behavior and formulas (explicit NinoCut definition)

- **Offset convention:** each channel offset is a vec2 `[x, y]` in pixels clamped to -256..256 per axis. Positive x moves that channel right, positive y moves it down: output pixel (x, y) samples that channel at `(x - offset_x, y - offset_y)`. Three sample positions are used (one per channel), each reading color and alpha with nearest filtering.
- **Edge handling:** Reflect Edges **off** uses clamped nearest-edge sampling (wrap 0); **on** uses mirror wrap (wrap 2) for color and alpha, reflecting the frame edges.
- **Intensity:** each sampled channel is un-premultiplied by its own sampled alpha (`c = rgb / alpha`, 0 when alpha = 0), multiplied by Intensity/100 (0..200%) and clamped to 0..1. This removes any dark fringe from premultiplied transparent pixels before regaining the channel.
- **Alpha:** with `Composite` (default), output alpha is `max(ra * min(ri,1), ga * min(gi,1), ba * min(bi,1))` — the maximum alpha among the three channel samples, where a channel with Intensity 0 contributes no coverage and Intensity >100% does not increase coverage. With `Single Channel`, each channel contributes one third of its alpha (with the same `min(intensity, 1)` factor): `oa = (ra*min(ri,1) + ga*min(gi,1) + ba*min(bi,1)) / 3`. When all three channels overlap at original alpha 1, Single Channel recovers alpha 1; when two overlap, alpha is 2/3.
- **Normal result:** shifted straight channel values `(cr, cg, cb)` replace source RGB and are premultiplied by `oa`.
- **Apply Mode / Apply Mix:** the original source is un-premultiplied to straight RGB `(sr, sg, sb)`. For non-Normal modes, per channel `blend = blend_chan(sourceStraight, shiftedChannel, mode)` with Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten or Difference; `straight = mix(shiftedChannel, blend, Apply Mix/100)`; output = `straight * oa`. Apply Mix has no effect when Apply Mode is Normal, and a Normal early-out skips all blend math.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `red_offset` | vec2 | [-8, 0] | clamped -256..256 px per axis | Effect Controls | Red channel offset [x, y]; positive moves red right/down. |
| `green_offset` | vec2 | [0, 0] | clamped -256..256 px per axis | Effect Controls | Green channel offset [x, y]. |
| `blue_offset` | vec2 | [8, 0] | clamped -256..256 px per axis | Effect Controls | Blue channel offset [x, y]. |
| `red_intensity` | float | 100 | 0..200 % | Effect Controls | Red channel gain. |
| `green_intensity` | float | 100 | 0..200 % | Effect Controls | Green channel gain. |
| `blue_intensity` | float | 100 | 0..200 % | Effect Controls | Blue channel gain. |
| `alpha` | enum | "Composite" | Composite, Single Channel | Effect Controls | Maximum sampled alpha or one-third-per-channel alpha. |
| `reflect_edges` | bool | false | on / off | Effect Controls | Mirror-wrap samples outside the frame (on) or clamp to edge (off). |
| `apply_mode` | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference | Effect Controls | Blend of shifted result with original source. |
| `apply_mix` | float | 100 | 0..100 % | Effect Controls | Normal vs Apply Mode blend; ignored for Normal. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_anaglyph` | Red 8 px left, blue 8 px right, Composite alpha, Normal. |
| `prism_horizontal` | Red -14 px, blue +14 px, mirror edges. |
| `vertical_split` | Red 10 px up, blue 10 px down, mirror edges. |
| `diagonal_split` | Red [-12,-8], blue [12,8], mirror edges. |
| `triple_ghost` | Red [-12,0], green [6,-6], blue [12,0], Single Channel alpha, mirror edges. |
| `screen_blend` | Red -10 px, blue +10 px, Screen mode at 70% Apply Mix, mirror edges. |
| `red_only` | Zero offsets, green/blue intensity 0, Composite alpha: red channel only. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): red_offset [-8, 0], green_offset [0, 0], blue_offset [8, 0] px; intensities 100%; alpha Composite; Reflect Edges off; Apply Mode Normal; Apply Mix 100%.
- **Ranges** (undocumented officially, chosen here): intensities 0..200%; vec2 offsets clamped -256..256 px per axis in the shader (vec2 params carry no min/max keys in this manifest schema); Apply Mix 0..100%.
- **Approximations:** positive offsets move the channel right/down (the public docs say "moves channels out from the original image" without a sign convention). Reflect Edges is implemented as mirror wrap for both color and alpha samples; with it off, clamped edge sampling is used. Intensity above 100% scales color only and does not increase alpha coverage beyond the sampled alpha. Apply Mode blends the shifted straight channels with the original straight source and keeps the misalignment alpha; Apply Mix blends that result with Normal. Apply Mode options are not enumerated in the public table and follow sibling BCC/MainFX conventions.
- **Not implemented:** Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor, GPU rendering selector, Continuum factory presets. Mix with Original is not in the public control list for this effect and is omitted. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** single shader, no passes, no loops. Three shifted sample positions (R, G, B); each reads one color channel and alpha (6 nearest fetch operations total). Normal Apply Mode early-outs and skips all blend function evaluation. Cost is independent of offset magnitude and Reflect Edges. Host budget: `min(2,000,000,000, 200,000,000 + width * height * 1024)`; no CLI renders were run in this wave, so verify fuel at the target size.
- **State / determinism:** stateless and deterministic; RGBA8 same-size output, 32-bit float math.
