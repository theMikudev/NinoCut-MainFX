# MathOps

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_mathops` (clean-room remake of Boris FX Sapphire 2027 MathOps, Composite category). Primary source: public Sapphire documentation (`https://borisfx.com/documentation/sapphire/ae/mathops/`).

MathOps combines two clips using one of 17 mathematical operations. The colors of either input can be adjusted with Lights, Darks and Saturation before the operation and the result after it. Source B is an optional image input, Swap Inputs exchanges A/B (and which clip A/B parameters affect), and an optional Mask input gates the effect against the original Source clip.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | Source A | yes | Current layer; the first input clip. RGBA8 premultiplied. |
| `source_b` | image | no | Source B clip. Sampled 1:1 at `(x, y)` (bilinear, clamp wrap). Omitted = zeros (transparent black). |
| `mask` | matte | no | Mask matte. Monochrome via `mask_use` (Luma = Rec.709 luma of RGB, Alpha = alpha), blurred with Blur Mask, inverted if `invert_mask`; white = effect result, black = original Source clip. Omitted = effect applies everywhere. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `operation` | enum | Add | Add, Subtract, Multiply, Divide, Screen, Average, Overlay, Minimum, Maximum, Difference, Xor, Xor Bits, And Bits, Or Bits, Mod, Round, Bounce | Per-channel RGB math (formulas below). |
| `swap_inputs` | bool | false | | Swaps A and B inputs; A* parameters then affect Source B and B* parameters affect source. |
| `a_lights` | float | 1 | 0..8 | Scales A. |
| `a_darks` | float | 0 | -8..8 | Dark-region offset for A. |
| `a_saturation` | float | 1 | 0..8 | Saturation of A around Rec.709 luma. |
| `b_lights` | float | 1 | 0..8 | Scales B. |
| `b_darks` | float | 0 | -8..8 | Dark-region offset for B. |
| `b_saturation` | float | 1 | 0..8 | Saturation of B. |
| `dest_lights` | float | 1 | 0..8 | Scales the result. |
| `dest_darks` | float | 0 | -8..8 | Dark-region offset for the result. |
| `dest_saturation` | float | 1 | 0..8 | Saturation of the result. |
| `opacity` | enum | Normal | Normal, All Opaque, As Premult | Opacity handling. |
| `mask_use` | enum | Luma | Luma, Alpha | Monochrome conversion of the Mask input. |
| `blur_mask` | float | 0.05 | 0..4 (x short side) | Gaussian sigma of the mask blur = value * min(width, height) px. |
| `invert_mask` | bool | false | | Inverts the blurred mask. |

Documented defaults kept: Operation Add, Swap Inputs off, Lights 1, Darks 0, Saturation 1, Opacity Normal, Mask Use Luma, Blur Mask 0.05, Invert Mask off. Practical caps replace Sapphire's "0 or greater"/"any": Lights 0..8, Darks -8..8, Saturation 0..8, Blur Mask 0..4.

## Clean-room algorithm

### 1. Inputs and opacity

- Stored layers: Source A (source) and Source B (`source_b`, zeros if absent). `swap_inputs` exchanges them; A/B parameters apply to the effective A/B layers.
- `Normal`: unpremultiply each input's stored RGB by its alpha (zero alpha -> black); working alphas are the stored alphas. `All Opaque`: use stored RGB directly as opaque color, alpha 1. `As Premult`: use stored RGB directly as already-premultiplied color, alphas stay stored.
- Result alpha = Source A effective alpha (1 in All Opaque). Normal premultiplies the result RGB by this alpha at the end; As Premult leaves the operated RGB as premultiplied; All Opaque outputs alpha 1.

### 2. Tone (A, B, Dest)

Order: Saturation `l + (c - l) * sat` with `l = 0.2126r + 0.7152g + 0.0722b` -> Lights `c * lights` -> Darks `c + darks * max(1 - c, 0)`; clamped 0..1. Applied to A and B before the operation, and to the operation result (Dest*) after it.

### 3. Operations

Let `a` = Source A working value, `b` = Source B working value, both 0..1 (after A/B tone). Result is clamped 0..1 before Dest tone.

| Operation | Formula |
| --- | --- |
| Add | a + b |
| Subtract | a - b |
| Multiply | a * b |
| Divide | b > 1e-6 ? a / b : 0 (clamped at 1) |
| Screen | a + b - a*b |
| Average | (a + b) / 2 |
| Overlay | b < 0.5 ? 2ab : 1 - 2(1-a)(1-b) (A is the source, B the backdrop) |
| Minimum / Maximum | min(a, b) / max(a, b) |
| Difference | abs(a - b) |
| Xor | a + b - 2ab (continuous exclusive-or; selects where exactly one matte is white) |
| Xor Bits / And Bits / Or Bits | 8-bit bitwise XOR / AND / OR of `round(a*255)` and `round(b*255)`, LSB-first loop, / 255 |
| Mod | b > 1e-6 ? mod(a, b) : 0 (floor remainder) |
| Round | b > 1e-6 ? floor(a / b + 0.5) * b : 0 (A rounded to B step size) |
| Bounce | b > 1e-6 ? triangle wave of A with period 2b : 0 (`t = mod(a, 2b)`; `t <= b ? t : 2b - t`) |

### 4. Mask and output

When `mask` is supplied, passes `mo_mask_h`/`mo_mask_v` blur the monochrome mask (Luma or Alpha) with a 5-tap separable Gaussian, sigma = `clamp(blur_mask,0,4) * min(width, height)` px (single center sample when sigma <= 0.0001; passes early-out to zero when no mask input exists). Shader computes `m = clamp(blurred mask, 0, 1)`, flips to `1 - m` if `invert_mask`, and interpolates RGBA between the original Source clip (stored premultiplied RGBA, black) and the effect result (white). Without a mask input, the effect result is output directly. RGBA8 output is clamped 0..1, same dimensions.

## Clean-room approximations and limitations

- Sapphire does not document internal formulas. Explicit NinoCut choices: Overlay orientation (A over backdrop B), continuous Xor = A + B - 2AB (distinct from Difference on midtones), bitwise ops on 8-bit quantized values, Bounce as triangle wave of period 2B, floor-mod semantics for Mod / negative values, zero-divisor fallbacks (0), tone order Saturation -> Lights -> Darks, and the mask being auto-enabled whenever `mask` is passed (no separate Mask = None popup in NinoCut).
- No separate Matte input exists on MathOps; the Mask is only the optional `mask` input.
- Alpha is not combined mathematically: it comes from Source A (1 in All Opaque); RGB operations on matte images (opaque black/white clips) behave as expected.
- Mocha/tracking and host preset UI are not included.

## Limits and fuel

- Output RGBA8, same dimensions. 2 mask passes + shader = 3 passes.
- Cost: mask passes 5 taps x 1/3/4 channel reads only when the mask input is present (otherwise immediate zero early-out); shader 4 source_b loads when present, constant arithmetic, plus an 8-iteration loop only for Xor/And/Or Bits (3 channels).

## Presets

| Preset | Description |
| --- | --- |
| `add_default` | Documented defaults. |
| `subtract_b` | Subtract Source B from Source A. |
| `multiply_intersect` | Multiply with Dest Lights 1.2. |
| `screen_union` | Screen. |
| `difference_mix` | Difference with Dest Saturation 1.1. |
| `divide_unpremult` | Divide. |
| `xor_bits_dither` | Xor Bits, Dest Lights 1.2, Dest Saturation 1.15. |
| `bounce_bands` | Bounce, A Lights 1.5, Dest Saturation 1.2. |
| `swapped_mod` | Mod, Swap Inputs on, A Lights 2, B Lights 0.5. |
| `masked_lighten` | Maximum, Blur Mask 0.03, Invert Mask on (needs mask input). |

## Build

`Build.exe --dir . --check --json` then `Build.exe --dir . --out <path>/plugin.wasm --no-package --json` (SDK 1.8.0).
