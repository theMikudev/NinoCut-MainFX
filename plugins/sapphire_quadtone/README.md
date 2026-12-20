# QuadTone

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_quadtone` (catalog `fx-sapphire-quadtone`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **QuadTone** effect (Adjust category, plug-in identifier S_QuadTone). No Sapphire source code was copied; formulas not published by Boris FX are clean-room choices documented below.

## Behavior

QuadTone takes the brightness of the source clip as its interpolating value and blends between four specified colors: Color0 (darker regions), Color1 (dark gray), Color2 (light gray), Color3 (brighter regions). Stop positions come from Color0..Color3 At Bright; Softness 01/12/23 scale the softness of each color-pair interpolation.

## Clean-room formulas

- **Source:** RGBA8 is premultiplied; straight `S = clamp(rgb / a, 0, 1)` (0 when `a <= 0.00001`); alpha copied unchanged, RGB re-premultiplied.
- **Brightness:** `Y = clamp(0.2126 R + 0.7152 G + 0.0722 B, 0, 1)`.
- **Stops:** active stops (id 0..3) are sorted ascending by At Bright with a stable 4-element bubble network, so out-of-order positions still work. `Y <= ` first key gives the first stop color; otherwise the pixel lies in the segment between neighboring sorted stops a and b: `u = clamp((Y - key_a) / max(key_b - key_a, 1e-6), 0, 1)` (clamped to 1 past the last stop).
- **Softness:** segment effective softness = `max(Softness, 0.001) * scale`, where `scale` is Softness01 for the original Color0-Color1 pair, Softness12 for Color1-Color2, Softness23 for Color2-Color3, and the average of the three scales for non-adjacent pairs after sorting. Weight `w = ease(u, s)` with `ease(u, s) = 0.5 + 0.5 * sign(2v - 1) * |2v - 1|^(1/s)`, `v = smoothstep(0, 1, u)` (exponent clamped 0.01..1024). Result = `mix(color_a, color_b, w)`. Softness 1 gives a plain smoothstep; smaller values sharpen toward hard steps.
- **Mix With Source:** `weight = (1 - clamp(Mix With Source, 0, 1)) * mask`; final straight `mix(S, result, weight)`.
- **Mask:** optional `mask` matte, active when `use_mask` is on and a mask is supplied. White = mapped result, black = source. Luma = Rec.709 luma of stored mask RGB; Alpha = mask alpha. `Blur Mask` sigma px = `clamp(Blur Mask, 0, 4) * 8` (0..32 px), normalized 3x3 bilinear-tap Gaussian grid (nearest below sigma 0.05 px); `Invert Mask` flips after blur.
- **Neutral/early-outs:** `use_mask` off or missing skips all mask taps.

## Parameters

| Param | Default | Range | Notes |
| --- | --- | --- | --- |
| `color3` | [1, 1, 1] | color 0..1 | Brighter regions |
| `color2` | [0.66, 0.66, 0.66] | color 0..1 | Light gray regions |
| `color1` | [0.33, 0.33, 0.33] | color 0..1 | Dark gray regions |
| `color0` | [0, 0, 0] | color 0..1 | Darker regions |
| `softness` | 1 | 0.001..100 | Base softness |
| `softness_23` | 1 | 0.001..100 | Scales Color2-Color3 softness |
| `softness_12` | 1 | 0.001..100 | Scales Color1-Color2 softness |
| `softness_01` | 1 | 0.001..100 | Scales Color0-Color1 softness |
| `color3_at_bright`..`color0_at_bright` | 1, 0.66, 0.33, 0 | -8..8 (doc: any) | Stop positions |
| `mix_with_source` | 0 | 0..1 | 0 result, 1 source |
| `use_mask`, `mask_use`, `blur_mask`, `invert_mask` | false, Luma, 0.05, false | | Optional mask |

## Presets

- `default_grayscale` - documented defaults.
- `sepia_quad` - warm brown-to-cream ramp.
- `teal_orange_quad` - teal shadows to orange highlights, Softness 0.9, Softness 12 0.5.
- `crisp_posterize` - vivid four-color bands, Softness 0.15, scales 0.5.
- `navy_cream_lift` - shifted stops 0.08/0.36/0.66/0.92, Softness 0.8, 10% source bleed.
- `masked_luma_quad` - Luma mask, 16 px blur (supply `--effect-input mask=...`).
- `masked_alpha_inverted_quad` - inverted Alpha mask, 12 px blur (supply `--effect-input mask=...`).

## Inputs / Output

- Input 0: `source` (RGBA8 premultiplied). Optional: `mask` (role `matte`).
- Output: RGBA8 premultiplied, same dimensions.

## Limitations

Mocha, host preset UI, motion blur, OCIO and other shared Sapphire controls are not implemented. Brightness weights, easing curve, sorting and soft-mask mapping are clean-room choices. Fuel: single direct shader, no passes; mask taps only when `use_mask` is on and a mask is supplied.
