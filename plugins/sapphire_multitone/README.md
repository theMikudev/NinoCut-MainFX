# MultiTone

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_multitone` (catalog `fx-sapphire-multitone`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **MultiTone** effect (Adjust category, plug-in identifier S_MultiTone). No Sapphire source code was copied; formulas not published by Boris FX are clean-room choices documented below.

## Behavior

MultiTone interpolates between up to eight colors (Color0 darkest, Color7 brightest) using source brightness as the interpolation value. Color0 and Color7 are always active; Color1..Color6 can be enabled or disabled. Disabled stops are skipped.

## Clean-room formulas

- **Source:** RGBA8 is premultiplied; straight `S = clamp(rgb / a, 0, 1)` (0 when `a <= 0.00001`), alpha copied unchanged and RGB re-premultiplied at the end.
- **Brightness:** `Y = clamp(0.2126 R + 0.7152 G + 0.0722 B, 0, 1)` (Boris FX documents "brightness" without weights).
- **Stops:** each active stop i has position `Color{i} At Bright`; disabled Color1..Color6 are sorted past every active stop (key 1000) using a stable bubble sort per pixel, so stops work even if the user gives them out of order. `Y <= ` first stop gives the first stop color; otherwise the pixel lies in a segment between neighboring sorted stops a and b: `u = clamp((Y - key_a) / max(key_b - key_a, 1e-6), 0, 1)` (values beyond the last stop clamp to 1).
- **Easing / Softness:** segment weight `w = ease(u, Softness)` where `ease(u, s) = 0.5 + 0.5 * sign(2v - 1) * |2v - 1|^(1/s)` and `v = smoothstep(0, 1, u)` (exponent clamped to 0.01..1024). Softness 1 gives a plain smoothstep; smaller values sharpen toward a hard step at 0.001; larger values soften. Result = `mix(color_a, color_b, w)`.
- **Mix With Source:** `weight = (1 - clamp(Mix With Source, 0, 1)) * mask`; final straight `mix(S, result, weight)`.
- **Mask:** optional `mask` matte, active when `use_mask` is on and the input is supplied. White = mapped result, black = original source. Luma = Rec.709 luma of stored mask RGB; Alpha = mask alpha. `Blur Mask` sigma px = `clamp(Blur Mask, 0, 4) * 8` (0..32 px), normalized 3x3 bilinear-tap Gaussian grid (nearest when sigma < 0.05); `Invert Mask` flips after blur.
- **Neutral/early-outs:** `use_mask` off or missing skips all mask sampling; Mix With Source 1 returns the source (after alpha re-premultiplication).

## Parameters

| Param | Default | Range | Notes |
| --- | --- | --- | --- |
| `color7`..`color0` | [1,1,1], [1,0.87,0.545], [1,0.71,0.173], [1,0.463,0], [0.89,0.25,0], [0.58,0,0], [0.3,0,0], [0,0,0] | color 0..1 | Documented Sapphire defaults |
| `color6_enable`..`color1_enable` | true | bool | Disable intermediate stops |
| `color7_at_bright`..`color0_at_bright` | 1, 0.85, 0.75, 0.6, 0.45, 0.3, 0.15, 0 | -8..8 (doc: any) | Stop positions |
| `softness` | 1 | 0.001..100 (doc: 0.001+) | Sharpens/smooths the ramp |
| `mix_with_source` | 0 | 0..1 | 0 result, 1 source |
| `use_mask`, `mask_use`, `blur_mask`, `invert_mask` | false, Luma, 0.05, false | | Optional mask |

## Presets

- `default_fire_ramp` - documented defaults (black -> dark red -> red -> orange -> gold -> white).
- `sunset_tritone` - Color2..Color5 disabled; violet, coral, cream.
- `duotone_teal_orange` - only Color0 and Color7 active, Softness 1.2.
- `hard_posterize` - vivid eight-color ramp, Softness 0.05.
- `pastel_rainbow` - pastel eight-color ramp, Softness 1.6, 15% source bleed.
- `masked_luma_ramp` - Luma mask, 16 px blur (supply `--effect-input mask=...`).
- `masked_alpha_ramp` - inverted Alpha mask, 12 px blur, 10% source bleed (supply `--effect-input mask=...`).

## Inputs / Output

- Input 0: `source` (RGBA8 premultiplied). Optional: `mask` (role `matte`).
- Output: RGBA8 premultiplied, same dimensions.

## Limitations

Mocha, host preset UI, motion blur, OCIO and other shared Sapphire controls are not implemented. "Source brightness" weights, ramp shape (smoothstep family), sorting of out-of-order/disabled stops, soft mask mapping and caps on "any" ranges are clean-room choices. Fuel: single direct shader; mask taps (up to 9 bilinear taps per pixel) only when `use_mask` is on and a mask is supplied.
