# BCC+ Vector Blur Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_vector_blur_dissolve` — a clean-room remake of the Boris FX Continuum 2027 **BCC+ Vector Blur Dissolve** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming/revealed clip (`--effect-input to=shot2.png`). An optional **`map`** map input supplies an external vector field (`--effect-input map=vectors.png`). Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source unchanged and `completion >= 100` returns nearest `to` unchanged via early-outs that bypass vector analysis, streaks, prism and grade.
2. **Eased ramp + envelope.** `t = completion/100`. Ease In blends toward `t²`, Ease Out blends toward `1-(1-u)²`, then Ease Mid blends toward smoothstep `u²(3-2u)`. The blur envelope is `pow(max(4u(1-u), 0), 1 + ease_mid/100)`, peaking at the midpoint. The underlying dissolve mixes `source` and `to` by eased `u`.
3. **Vector map selection.** `Vector Map = External Map` uses the optional `map` input nearest/clamped when available and otherwise falls back to the transition image. For `Transition Image`, `Vector Map Layer` selects **Blur Source** (mix of source and to by raw completion progress), **Source Layer** (outgoing source) or **Reveal Layer** (incoming to). `Channel` extracts Red, Green, Blue, Alpha, Luminance (`0.2126R+0.7152G+0.0722B`), Hue (HSV-style normalized 0..1) or Saturation from that image.
4. **Map Softness + Bias.** If `Map Softness > 0`, the center scalar is a bounded 5-tap cross average (offset `value/2` px, center 0.4, neighbours 0.15). `Bias` (clamped -100..100) shifts the scalar by `+0.5*bias/100` before clamping to 0..1. `Falloff` sets strength `(1 - falloff/100) + (falloff/100)*smoothstep(0.25, 1, shifted_map)`, so 0 = uniform full blur and 100 = blur concentrated on bright map regions.
5. **Vector Type.**
   - **Value:** direction angle `theta = radians(angular_offset) + 2*pi*cycles*shifted_map`; `(ux, uy) = (cos theta, sin theta)`; amplitude = Falloff strength.
   - **Gradient:** central differences of raw map values at `x±1` / `y±1`, damped by `1/(1 + map_softness_px/2 * 0.5)`. Gradient angle `atan2(gy, gx) + radians(angular_offset) + 2*pi*(cycles - 1)*shifted_map` (angular offset only when the gradient is zero). Gradient magnitude shape `clamp(hypot(gx, gy)*8, 0, 1)` is compressed by **Gradient Flattening**: `mix(shape, 0.65 + 0.35*shape, flattening/100)`; amplitude is that value times Falloff strength.
6. **Streak kernel.** Total displacement span `blur_length * env * amplitude` px. Five taps at offsets `(k/4 - 0.5) * span` for `k = 0..4` along `(ux, uy)` with normalized triangular weights `[0.1, 0.2, 0.4, 0.2, 0.1]`. Taps use nearest sampling and Edge Mode: **Transparent** drops out-of-frame taps, **Repeat** clamps edge pixels, **Reflect** mirrors, **Wrap** tiles.
7. **Apply Blur To + reveal reversal.** **Dissolve** streaks both layers on the same vector then mixes them by eased `u`. **Outgoing** streaks only source, then mixes with sharp `to`. **Incoming** streaks only `to`, then mixes with sharp source. **Incoming and Outgoing** streaks both separately then mixes. **Off** (and Blur Length 0 or zero amplitude) produces the plain eased dissolve. In Incoming and Incoming-and-Outgoing modes, `Reverse Blur on Reveal` flips the vector for `to` so its streaks oppose the outgoing blur.
8. **Prism Group.** When Enable is on and a streak is active, each tap gets a distance colour from `Short Color` (center) through `Mid Color` to `Long Color` (outer taps) by `dt = abs(k-2)/2`. Tap RGB is multiplied by `mix(1, 0.30 + 1.40*color, 0.7)` per channel; alpha is untouched. This tints shorter and longer portions of the streak differently, giving chromatic separation along the blur direction.
9. **Color Correct Group.** Un-premultiplies the result, applies channel gains, temperature, cyan/magenta, luma saturation, hue rotation, brightness/contrast and gamma, then re-premultiplies. Neutral defaults skip grading.

### Clean-room approximations and limits

- The public research documents 54 listed controls/modes across Vector Blur Group (Vector Type with Value/Gradient, Blur Length, Angular Offset, Bias, Falloff, Cycles, Gradient Flattening, Edge Mode with Transparent/Repeat/Reflect/Wrap, Vector Map, Channel with Red/Green/Blue/Alpha/Luminance/Hue/Saturation, Map Softness), Prism Group (Enable, Short/Mid/Long Color, Vector Map Layer with Blur Source/Source Layer/Reveal Layer, Apply Blur To with Dissolve/Outgoing/Incoming/Incoming and Outgoing/Off, Reverse Blur on Reveal), Color Correct (10 controls) and Animation Tuning (Ease In, Ease Mid, Ease Out). Defaults, ranges, formulas and presets are not published; all numeric defaults, bounds, vector formulas, envelope, 5-tap kernel weights, prism tint math, fallback behavior and preset values are original clean-room choices.
- **Blur Source** is interpreted as the source/to mixture at raw completion progress; **Vector Map** is modeled as the enum **Transition Image / External Map** with optional `map` input (missing external maps fall back to the transition image). External maps should be pre-sized to the layer dimensions.
- **Prism** is a per-tap distance tint (short/mid/long colour gradient) rather than a separate spectral renderer; it is off for the plain dissolve/Off path where no streak exists. **Reverse Blur on Reveal** is ignored in Dissolve mode because the composite is streaked on a single vector.
- Host-only controls **OSC Enable** and **GPU Rendering** are omitted, as are shared host features not in the documented control list (Mocha/Pixel Chooser masks, Compare Mode, Preserve Alpha, Mix with Original).
- **Taps / fuel:** single shader, no passes. Mid-transition streak path: 5 taps × 2 layers × 4 channels = 40 nearest reads/pixel in Dissolve or Incoming-and-Outgoing modes (20 in Outgoing/Incoming-only). Vector-map analysis adds 1 sample (default Value, Map Softness 0) up to 9 samples (Value with softness: center + 4 taps; Gradient adds 4 neighbour samples). Each map sample reads up to 8 channels for Blur Source or 4 for a single layer/external map. Worst case (both layers streaked, Gradient, Map Softness > 0, Vector Map Layer = Blur Source) is <= 40 + 9×8 = 112 nearest reads/pixel; endpoints, Off and zero-length paths cost far less. Constant bounded work, inside the host budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 % | Main | Transition progress; exact 0 = source, 100 = to. |
| vector_type | enum | Value | Value / Gradient | Vector Blur Group | Vector-field derivation method. |
| blur_length | float | 40 | 0..200 px | Vector Blur Group | Peak streak length, scaled by envelope and amplitude. |
| angular_offset | float | 0 | -360..360 deg | Vector Blur Group | Rotates the vector field. |
| bias | float | 0 | -100..100 % | Vector Blur Group | Shifts map values before vector derivation. |
| falloff | float | 50 | 0..100 % | Vector Blur Group | Attenuates blur away from strongest map values. |
| cycles | float | 1 | 0.1..8 | Vector Blur Group | Directional cycle frequency. |
| gradient_flattening | float | 0 | 0..100 % | Vector Blur Group | Compresses gradient magnitude variation. |
| edge_mode | enum | Repeat | Transparent / Repeat / Reflect / Wrap | Vector Blur Group | Out-of-frame streak tap handling. |
| vector_map | enum | Transition Image | Transition Image / External Map | Vector Blur Group | Vector field source. |
| channel | enum | Luminance | Red / Green / Blue / Alpha / Luminance / Hue / Saturation | Vector Blur Group | Scalar field component. |
| map_softness | float | 0 | 0..20 px | Vector Blur Group | 5-tap pre-softening of the vector map. |
| prism_enable | bool | true | bool | Prism Group | Enables short/mid/long streak tinting. |
| short_color | color | #3366ff | color | Prism Group | Center (short-distance) streak tint. |
| mid_color | color | #33cc66 | color | Prism Group | Mid-distance streak tint. |
| long_color | color | #ff4433 | color | Prism Group | Outer (long-distance) streak tint. |
| vector_map_layer | enum | Blur Source | Blur Source / Source Layer / Reveal Layer | Prism Group | Transition image feeding the vector map. |
| apply_blur_to | enum | Dissolve | Dissolve / Outgoing / Incoming / Incoming and Outgoing / Off | Prism Group | Component(s) receiving the vector blur. |
| reverse_blur_on_reveal | bool | false | bool | Prism Group | Reverses vector direction for the incoming image. |
| hue | float | 0 | -180..180 deg | Color Correct Group | Hue rotation. |
| saturation | float | 100 | 0..400 % | Color Correct Group | Saturation about luma. |
| brightness | float | 0 | -100..100 % | Color Correct Group | Additive brightness. |
| contrast | float | 100 | 0..400 % | Color Correct Group | Contrast around mid-gray. |
| gamma | float | 1 | 0.1..4 | Color Correct Group | Gamma exponent. |
| temperature | float | 0 | -100..100 % | Color Correct Group | Cool to warm balance. |
| cyan_magenta | float | 0 | -100..100 % | Color Correct Group | Cyan (negative) to magenta (positive). |
| red | float | 100 | 0..400 % | Color Correct Group | Red gain. |
| green | float | 100 | 0..400 % | Color Correct Group | Green gain. |
| blue | float | 100 | 0..400 % | Color Correct Group | Blue gain. |
| ease_in | float | 20 | 0..100 % | Animation Tuning Group | Quadratic ease-in blend. |
| ease_mid | float | 20 | 0..100 % | Animation Tuning Group | Smoothstep blend + envelope sharpening. |
| ease_out | float | 20 | 0..100 % | Animation Tuning Group | Quadratic ease-out blend. |

## Inputs and output

- Inputs: implicit `source` (outgoing clip A); **`to`** (role `image`, required) = incoming clip B; **`map`** (role `map`, optional) = external vector map for `vector_map = External Map`. Example: `--effect-input to=shotB.png --effect-input map=vectors.png`.
- Output: `rgba8`, same dimensions. Animate `completion` 0 -> 100.

## Presets

`classic_vector` (defaults), `motion_streak` (long wrapped streaks, low Falloff), `gradient_flow` (Gradient mode, flattened gradients, soft map, no prism), `outgoing_smear` (Outgoing only, rotated red-channel field), `incoming_mirror` (Incoming only, reversed direction, Reflect edges), `chromatic_dissolve` (high-cycle chromatic dissolve with soft map and negative Bias).

## Build and test

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_vector_blur_dissolve' --check --no-package --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_vector_blur_dissolve' --out 'D:\fx\ninocut-fx-test\wave19\bcc_vector_blur_dissolve\plugin.wasm' --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_vector_blur_dissolve --effect-preset classic_vector --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
