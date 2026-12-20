# Hotspots

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_hotspots` (catalog `fx-sapphire-hotspots`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **Hotspots** effect (Adjust category, plug-in identifier S_Hotspots). No Sapphire source code was copied; every formula not published by Boris FX is a clean-room choice documented below.

## Behavior

Hotspots creates an image made up of source areas that exceed a brightness threshold, keeping the original source colors so hue and saturation are unchanged in the bright regions. It can be used to isolate bright regions or increase contrast.

## Clean-room formulas

- **Source handling (Opacity):** the RGBA8 input is premultiplied. `Normal` recovers straight RGB `S = clamp(rgb / a, 0, 1)` (0 when `a <= 0.00001`), works in straight RGB and re-premultiplies by the unchanged source alpha. `All Opaque` ignores alpha, uses stored RGB as straight and outputs alpha 1. `As Premult` works directly on stored RGB and clamps the result to source alpha, keeping source alpha.
- **Blur Input:** optional 5-tap Gaussian cross prefilter of the working RGB (center weight 1, four cardinal taps at `step = clamp(sigma * 0.7, 1, 12)` px, weight `exp(-0.5 * step² / sigma²)`, normalized), `sigma = clamp(Blur Input, 0, 16)` px. It only influences the hotspot decision; output colors still come from the unfiltered source. Off at default 0.
- **Hotspot membership:** brightness `Y = 0.2126 R + 0.7152 G + 0.0722 B` of the maybe-prefiltured working RGB. Effective threshold `T = max(Threshold + R*TAC.r + G*TAC.g + B*TAC.b, 0)` (Threshold Add Color raises the threshold on matching colors). Membership is a linear ramp of width 0.04 in brightness centered on T: `m = clamp((Y - T) / 0.04 + 0.5, 0, 1)` (soft anti-aliased edge; 1 = hotspot, 0 = dark).
- **Hotspot image:** base = source RGB x m (non-hotspot pixels go black). Saturation scales chroma around the base luma: `out = (m*Y) + Saturation * (m*S - m*Y)`; Brightness multiplies the result. Clamped to 0..1.
- **Mask:** optional `mask` matte (active when `use_mask` is on and the input is supplied). White = hotspot result, black = original source. `Mask Use` Luma uses `0.2126 R + 0.7152 G + 0.0722 B` of the stored mask channels; Alpha uses mask alpha. `Blur Mask` -> Gaussian sigma in pixels = `clamp(Blur Mask, 0, 4) * 8` (0..32 px), approximated by a normalized 3x3 grid of bilinear taps (single sample below sigma 0.05 px). `Invert Mask` flips the matte after blur.
- **Neutral/early-outs:** Blur Input 0 skips the prefilter; `use_mask` off (or no mask supplied) skips all mask sampling and uses weight 1.

## Parameters

| Param | Default | Range | Notes |
| --- | --- | --- | --- |
| `blur_input` | 0 | 0..16 px (doc: 0+) | Gaussian cross prefilter for hotspot detection |
| `threshold` | 0.7 | 0..4 (doc: 0+) | Brightness threshold |
| `threshold_add_color` | [0, 0, 0] | color 0..1 | Color-weighted threshold raise |
| `saturation` | 1 | -4..4 (doc: any) | Chroma scale around luma |
| `brightness` | 1 | 0..10 (doc: 0+) | Result gain |
| `opacity` | Normal | All Opaque / Normal / As Premult | Alpha handling |
| `use_mask` | false | bool | NinoCut switch to enable the optional mask input |
| `mask_use` | Luma | Luma / Alpha | Mask channel source |
| `blur_mask` | 0.05 | 0..4 (sigma x8 px) | Mask blur |
| `invert_mask` | false | bool | Invert matte |

## Presets

- `default_hotspots` - documented Sapphire defaults.
- `soft_bloom` - 2 px prefilter, threshold 0.55, Saturation 1.5, Brightness 1.15.
- `neon_pop` - 3 px prefilter, threshold 0.5, Saturation 2.2, Brightness 1.3.
- `warm_only` - threshold 0.5, Threshold Add Color [0, 0.25, 0.35], Saturation 1.35, Brightness 1.15.
- `masked_alpha` - mask alpha, 12 px mask blur, threshold 0.6 (supply `--effect-input mask=...`).
- `masked_luma_inverted` - inverted Luma mask, 16 px mask blur (supply `--effect-input mask=...`).

## Inputs / Output

- Input 0: `source` (RGBA8 premultiplied). Optional extra input: `mask` (role `matte`, not required).
- Output: RGBA8 premultiplied, same dimensions.

## Limitations

Mocha tracking, Load/Save Preset, motion blur, OCIO/color-management and other shared Sapphire host controls are not implemented. Documented "range any" controls are capped to finite sliders. The soft edge width (0.04 brightness), Rec.709 luma weights, Gaussian cross prefilter and 3x3 bilinear mask blur are clean-room approximations not published by Boris FX. Fuel: default path is a single direct shader with zero extra input taps; worst case (blur + mask) adds up to 5 source cross taps and 9 mask taps per pixel.
