# ShowBadColors

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_showbadcolors` (catalog `fx-sapphire-showbadcolors`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **ShowBadColors** effect (Adjust category, plug-in identifier S_ShowBadColors). No Sapphire source code was copied; formulas not published by Boris FX are clean-room choices documented below.

## Behavior

ShowBadColors identifies pixels whose values lie outside a given color range and flags all of them with the same color to make them easy to see. With the documented defaults (all ranges 0..1) an RGBA8 image is returned unchanged.

## Clean-room formulas

- **Source:** RGBA8 is premultiplied; straight `S = clamp(rgb / a, 0, 1)` (0 when `a <= 0.00001`). Color output re-premultiplies by source alpha and copies alpha unchanged; matte output is opaque.
- **Measurements (clean-room choices):**
  - Rec.709 luma `Y = 0.2126 R + 0.7152 G + 0.0722 B`.
  - Chroma `C = clamp(max(R, G, B) - min(R, G, B), 0, 1)` (the docs give only "chrominance value" 0..1).
- **High conditions** (any triggers High): any RGB channel > Max; any channel > matching component of Max Rgb; `Y > Max Luma`; `C > Max Chroma`.
- **Low conditions** (any triggers Low): any RGB channel < Min; any channel < matching component of Min Rgb; `Y < Min Luma`; `C < Min Chroma`.
- **Flagging:** bad pixels are written High Color or Low Color (straight, then premultiplied by source alpha). Good pixels pass through unchanged. When a pixel triggers both Low and High conditions, **High takes precedence** (clean-room choice; e.g. R below Min Rgb while B is above Max Rgb).
- **Output Matte:** when on, bad pixels become white (1,1,1,1) and good pixels black (0,0,0,1). Invert Matte flips the matte (black marks bad pixels). No effect unless Output Matte is on.
- **Neutral early-out:** when Min = 0, Max = 1, Min/Max Luma = 0/1, Min/Max Chroma = 0/1, Min Rgb = [0,0,0], Max Rgb = [1,1,1] and Output Matte is off, the shader returns the input pixels directly (strict `<`/`>` comparisons can never trigger for RGBA8).

## Parameters

| Param | Default | Range | Notes |
| --- | --- | --- | --- |
| `min` | 0 | 0..1 | Any channel below -> Low Color |
| `max` | 1 | 0..1 | Any channel above -> High Color |
| `min_luma` | 0 | 0..1 | Luma below -> Low Color |
| `max_luma` | 1 | 0..1 | Luma above -> High Color |
| `min_chroma` | 0 | 0..1 | Chroma below -> Low Color |
| `max_chroma` | 1 | 0..1 | Chroma above -> High Color |
| `min_rgb` | [0, 0, 0] | color 0..1 | Per-channel minimum |
| `max_rgb` | [1, 1, 1] | color 0..1 | Per-channel maximum |
| `high_color` | [1, 0, 0] | color 0..1 | High marker color |
| `low_color` | [0, 0, 1] | color 0..1 | Low marker color |
| `output_matte` | false | bool | Output white bad / black good matte |
| `invert_matte` | false | bool | Invert matte (needs output_matte) |

## Presets

- `default_identity` - documented defaults, identity for 8-bit input.
- `broadcast_legal` - luma 0.05..0.9, RGB 0.02..0.94, chroma <= 0.85.
- `chroma_warnings` - chroma 0.15..0.75, orange/cyan markers.
- `channel_clip_check` - Min 0.04, Max 0.96, per-channel Min/Max Rgb limits.
- `matte_bad_pixels` - white-on-black matte of out-of-range pixels.
- `matte_inverted_crush` - inverted matte flagging crush/clip, luma and chroma violations.

## Inputs / Output

- Input 0: `source` (RGBA8 premultiplied). No extra inputs.
- Output: RGBA8 premultiplied, same dimensions.

## Limitations

No shared Sapphire mask/opacity controls are documented for this effect and none are implemented. Chroma definition (max - min RGB), High-over-Low precedence, luma weights and opaque matte output alpha are clean-room choices. The checker works on 8-bit RGBA values, so thresholds at the exact 0 or 1 extremes are only exceeded by explicitly tightened ranges or per-channel limits. Fuel: pure per-pixel shader with a neutral early-out; zero sampling loops.
