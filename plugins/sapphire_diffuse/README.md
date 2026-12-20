# Diffuse

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_diffuse` (catalog `fx-sapphire-diffuse`, vendor Boris FX Sapphire 2027, category Film Effects & Grain, plug-in id S_Diffuse). Built only from the public Boris FX documentation summary and documented control table. No Sapphire source code was copied; all internal formulas are clean-room definitions documented below.

## Behaviour

Diffuse scrambles source pixels inside an area determined by Diffuse Amount; Rel Amount X/Y bias the diffusion horizontally/vertically.

### Coordinates, radius and wrap (clean-room)

- Output pixels are processed against a crop rectangle `crop_left..width-1-crop_right` x `crop_top..height-1-crop_bottom` (all four default to 0).
- **Diffuse Amount**: effective amount = `clamp(Diffuse Amount, 0, 10) * matte`. Pixel radius `R = min(effective_amount * 0.25 * min(width, height), 256)`. With the default 0.2 and a 1080p frame R is about 54 px.
- **Rel Amount** [X, Y]: multiplies the horizontal/vertical displacement amplitude (`R * RelX`, `R * RelY`), clamped to 0..100.
- **Jitter field**: a smooth value-noise field at cell size `clamp(R * 0.35, 2, 128)` px built from 4-corner bilinear interpolation (smoothstep) of `hash2` values, evaluated twice (x/y) in cropped, wrapped coordinates. It is static (not time-animated). The field gives a displacement in `[-amp, +amp]` per axis.
- **Wrap X / Wrap Y** (No / Tile / Reflect, default Reflect): applied to the cropped source rectangle. `No` returns transparent pixels beyond the crop bounds (both for output pixels outside the crop and for taps that leave the crop); `Tile` repeats the cropped rect; `Reflect` mirrors it.
- **Sampling (bounded taps)**: 5 bilinear taps per pixel — the jittered centre (weight 0.36) plus four diagonal taps at ±`R*0.35` px around it (weight 0.16 each) — so the effect is a bounded, blur-like diffusion rather than an unbounded particle scatter. Taps that fall outside the crop with Wrap `No` contribute nothing.

### Matte

- Optional `mask` input, active only when NinoCut `use_mask` is on and the input is supplied; without it the matte is 1.
- **Matte Use** Luma = Rec.709 luminance of straight mask RGB; Alpha = mask alpha. **Invert Matte** flips it. **Blur Matte** applies a fixed normalized 5-tap separable Gaussian at offsets `k*sigma` (`sigma = Blur Matte` px), like the Clouds implementation.
- Following the documented Sapphire behavior, the matte **scales Diffuse Amount** (gray values scale the diffusion amount, not a cross-fade). Where the matte is 0, the result is the unmodified source.

### Neutral / early-outs

- Effective amount <= 0.00001: output is the source unchanged (premultiplied RGBA), except that pixels outside a crop rectangle with Wrap `No` on the relevant axis are transparent (premultiplied 0).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| diffuse_amount | float | 0.2 | 0..10 | Amplitude of the pixel diffusion. Documented default 0.2, range 0 or greater; clean-room caps at 10. Radius = effective amount * 0.25 * min(width, height) px, max 256 px. |
| rel_amount | vec2 | [1,1] | 0..100 per axis | Relative horizontal/vertical amounts of diffusion. Documented default [1, 1], range 0 or greater. |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal access outside the cropped source bounds. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical access outside the cropped source bounds. |
| crop_top | float | 0 | 0..8192 px | Pixels cropped from the top. |
| crop_bottom | float | 0 | 0..8192 px | Pixels cropped from the bottom. |
| crop_left | float | 0 | 0..8192 px | Pixels cropped from the left. |
| crop_right | float | 0 | 0..8192 px | Pixels cropped from the right. |
| use_mask | bool | false | bool | NinoCut integration toggle for the optional mask input (Sapphire Matte: None default). |
| mask_use | enum | "Luma" | Luma, Alpha | Matte channel selection. |
| blur_mask | float | 0 | 0..100 px | Gaussian sigma of the fixed 5-tap separable matte blur. |
| invert_mask | bool | false | bool | Invert the matte. |

Not exposed: the host screen widget toggle **Show Diffuse Amount** (AE/Premiere-only UI control with no pixel effect). Documented "range 0 or greater" values are capped to finite slider bounds as noted.

## Inputs

- **mask** (optional, role matte, `--effect-input mask=<png>`): scales Diffuse Amount when `use_mask` is on.

## Presets

- `documented_defaults`: documented defaults (0.2, [1,1], Reflect/Reflect).
- `horizontal_streak`: 0.8 amount, Rel [3, 0.15], Tile/Reflect wrap.
- `vertical_tear`: 0.6 amount, Rel [0.1, 2.5], Reflect wrap.
- `pixel_scramble_tile`: 2.0 amount, Tile/Tile wrap.
- `soft_matte_wipe`: 1.2 amount through a blurred Luma matte (needs `--effect-input mask=...`).
- `no_wrap_crop_edges`: 0.5 amount, Rel [2, 2], No/No wrap, 8/8/16/16 px crop.
- `inverted_matte_edges`: 0.9 amount, Rel [2.0, 0.8], Alpha matte, blur 2, inverted (needs mask input).

## Cost, fuel and limits

- 3 rgba32f matte passes (mask prep, 5-tap horizontal blur, 5-tap vertical blur) + final shader = 4 of the 8 pass units. When the mask input is unavailable or `use_mask` is off, the passes exit immediately without sampling; with an active blurred matte they cost at most 1 + 5 + 5 scalar bilinear taps per pixel.
- Final shader: 8 `hash2` calls + 20 scalar bilinear input reads (5 RGBA taps) per pixel inside the crop; zero taps when the effective amount is 0 (early-out).
- Fuel is bounded and independent of the radius (radius only changes tap coordinates), so cost per pixel is constant even at large Diffuse Amount. Very large frames may still approach the host budget (200M + 1024 fuel/pixel, max 2B); there are no loops beyond the fixed 5-iteration tap loop and fixed 5-iteration mask loops.
- Clean-room approximations: the jitter field basis (value-noise hash), radius mapping (amount * 0.25 * min dimension, 256 px cap), 5-tap diagonal average, per-axis wrap application to the crop rect, and the fixed 5-tap matte blur are explicit definitions, not Boris FX internals. Mocha/tracking, preset browser and host widget are not implemented. Output is premultiplied RGBA8 at source dimensions.
