# BlurMotion

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_blurmotion` (catalog `fx-sapphire-blurmotion`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **BlurMotion** effect (Blur+Sharpen category, plug-in identifier S_BlurMotion). No vendor code was copied; algorithms that Boris FX does not publish are documented clean-room choices.

## Documented Sapphire behavior

- Produces motion blur of the source clip between the From and To transformations specified: radial zoom blurs, rotation blurs, directional blurs and combinations. From and To are spatial transformations, not time settings.
- **Mode**: Blur Color blurs all channels; Blur Mono makes the source monochrome and blurs the single channel (faster).
- **Center** (X & Y, [0 0]): center of rotation and zoom, in screen coordinates relative to the frame center.
- **From / To Z Dist** (default 1 / 0.8, 0.001 or greater): distance of the transformation; increase to zoom out, decrease to zoom in.
- **From / To Rotate** (default 0, any degrees): rotation angle about the center.
- **From / To Shift** (X & Y, [0 0]): horizontal/vertical translation for directional motion.
- **Exposure Bias** (default 0.5, 0..1): 0 = more exposure at the From end, 0.5 = equal, 1 = more exposure at the To end.
- **Brightness** (default 1, 0 or greater): scales result brightness.
- **Wrap** X & Y (No / Tile / Reflect, default [No No]): access outside the source borders: black, repeat, mirrored repeat.
- **Blur Res** (Full / Half / Quarter, default Full): resolution factor for the blur.
- **Subpixel** (default on): better quality, slightly slower blur.
- **Blur Matte / Invert Matte / Matte Use** (Luma/Alpha): optional Matte input scales the amount of motion blur per destination pixel.
- **Opacity** (All Opaque / Normal / As Premult).
- **Crop Top / Bottom / Left / Right** (default 0, 0 or greater): select a rectangular subsection of the input; exposed borders are transparent with Wrap No, or wrapped with Tile/Reflect.
- On-screen widget toggles (Show Center / From Transfm / To Transform / From Shift / To Shift) are host UI controls and are not exposed.

## NinoCut clean-room math

### Coordinates and transforms

Output pixel centers are integer coordinates `(x, y)`; frame center is `((width-1)/2, (height-1)/2)`. `Center` is a normalized offset from the frame center: `cx = (width-1)/2 + Center.x * width`, `cy = (height-1)/2 + Center.y * height`. `Shift` is a normalized frame fraction translation: `shiftPx = (Shift.x * width, Shift.y * height)`.

A forward transformation maps source point `s` to output point `p = center + shiftPx + (1/z) * Rot(theta) * (s - center)`, where positive theta rotates clockwise on screen (y down) and scale = 1/z (larger Z = zoom out). Its inverse, used for sampling at path parameter `t`, is:

`z(t) = mix(FromZ, ToZ, t)`, `theta(t) = mix(FromRotate, ToRotate, t)`, `shift(t) = mix(FromShift, ToShift, t)`

`s(t) = center + z(t) * Rot(-theta(t)) * (p - center - shift(t)*frameSize)`

The transformation parameters are interpolated linearly along `t in [0, 1]`; the rotation matrix is advanced incrementally per sample (cos/sin of the start angle and constant per-step angle).

### Trajectory accumulation

- Sample count `N` from **Blur Res** (clean-room approximation of the resolution factor): Full = 12, Half = 8, Quarter = 4 samples at `t_i = i / (N - 1)`, `i = 0..N-1`.
- **Exposure Bias** weight: `w_i = 1 + (2*bias - 1) * (2*t_i - 1)` — bias 0 weights the From end (w = 2 at t=0, 0 at t=1), 0.5 weights every sample equally, 1 weights the To end. Result = `sum(w_i * sample_i) / sum(w_i)`.
- Sampling: **Subpixel on** = bilinear filtering at fractional coordinates; **Subpixel off** = nearest sampling.
- With identical Wrap X/Y and no crop, the built-in wrap mode (clamp / repeat / mirror) is used directly. When Wrap X and Wrap Y differ or crop is active, coordinates are wrapped in the shader with period `hi - lo + 1` (Tile = floor-mod, Reflect = mirrored triangle wave, clamped into the rectangle) and sampled with clamp filtering.
- **Wrap No** outside the frame is transparent (0,0,0,0) — clean-room equivalent of "black beyond the borders" in premultiplied RGBA, so with Normal opacity the background stays transparent.

### Working space and Opacity

- **Normal**: sampled premultiplied RGBA is unpremultiplied to straight RGB (0 when alpha <= 0.00001); straight RGB and alpha are accumulated separately; the result is premultiplied by the accumulated alpha.
- **All Opaque**: input alpha is ignored (treated as 1 after unpremultiplying stored RGB); RGB accumulated straight; output alpha 1.
- **As Premult**: stored premultiplied RGB and alpha are accumulated directly; output RGB is clamped to accumulated alpha.
- **Blur Mono**: working RGB of each sample is replaced by Rec.709 luma (0.2126, 0.7152, 0.0722) before accumulation (same for the unblurred source used by the matte).
- **Brightness** multiplies the accumulated blurred RGB (clamped 0..8); it is not applied to the unblurred matte-black source.

### Crop

Crop values are pixel amounts clipped to the frame: `L = clamp(crop_left, 0, width-1)`, `R = max(width-1 - clamp(crop_right, 0, width-1), L)`, and similarly `T`, `B`. The active source rectangle is `[L,R] x [T,B]`:

- **Wrap No**: samples outside the rectangle (and destination pixels outside it for the unblurred source) are transparent; the exposed borders are transparent.
- **Tile / Reflect**: coordinates outside the rectangle wrap/repeat within it (see wrap math above), filling the frame with the cropped source.
- **Default** (all crops 0): rectangle is the full frame; code path uses the direct built-in wrap.

### Matte

Extra optional input `matte` (role matte). `use_matte` (default off, Sapphire Matte: None) enables it. `mask_prep` = straight matte RGB Rec.709 luma or matte alpha; `mask_blur_h/v` = normalized 5-tap separable Gaussian at offsets `k*sigma` (weights `exp(-0.5*k^2)/2.4837318858`, sigma = Blur Matte px, capped 100) when Blur Matte >= 0.0001, otherwise copy. Invert Matte applies `M = 1 - M`. The destination pixel is `out = mix(unblurred_source, blurred_result, M)` in premultiplied output space (white = full motion blur, black = unblurred source). The unblurred source is sampled at the destination pixel through the same crop/wrap rules and uses the same Opacity/Mono normalization (without Brightness).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "Blur Color" | Blur Color, Blur Mono | Full color or monochrome blur. |
| center | vec2 | [0,0] | normalized offset | Rotation/zoom center relative to frame center. |
| from_z / to_z | float | 1 / 0.8 | 0.001..100 | From/To Z distance (zoom). |
| from_rotate / to_rotate | float | 0 / 0 | -3600..3600 deg (docs any) | From/To rotation about center. |
| from_shift / to_shift | vec2 | [0,0] / [0,0] | normalized frame fraction | From/To translation. |
| exposure_bias | float | 0.5 | 0..1 | Path weighting: 0 From, 0.5 even, 1 To. |
| brightness | float | 1 | 0..8 (docs 0+) | Brightness scale of blurred result. |
| wrap_x / wrap_y | enum | "No" / "No" | No, Tile, Reflect | Horizontal/vertical out-of-bounds access. |
| blur_res | enum | "Full" | Full, Half, Quarter | Path sample count 12 / 8 / 4 (clean-room approximation). |
| subpixel | bool | true | bool | Bilinear (on) vs nearest (off) sampling. |
| use_matte | bool | false | bool | NinoCut switch for the optional matte input. |
| blur_matte | float | 0 | 0..100 (px sigma) | Gaussian blur of the matte. |
| invert_matte | bool | false | bool | Invert matte after blur. |
| matte_use | enum | "Luma" | Luma, Alpha | Matte extraction. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity handling. |
| crop_top / bottom / left / right | float | 0 | 0..1024 px (docs 0+) | Crop rectangle for the processed source. |

## Presets

| Preset | Description |
| --- | --- |
| zoom_in_default | Documented defaults: From Z 1 to To Z 0.8. |
| zoom_out_pull | Zoom-out pull from Z 1 to 1.35. |
| spin_clockwise | 20 degree clockwise rotation blur. |
| directional_slide | Horizontal shift blur -0.12 to +0.12. |
| diagonal_whip | Diagonal shift blur [-0.1,-0.08] to [0.1,0.08]. |
| radial_spin_combo | Zoom-in to Z 0.6 with 12 degree spin, bias 0.6. |
| mono_zoom | Blur Mono zoom from Z 1 to 0.75. |
| tile_zoom_out | Tile wrap both axes, Z 1 to 1.4. |
| matte_luma_zoom | Zoom to Z 0.7 scaled by blurred matte luma (supply `--effect-input matte=...`). |
| crop_reflect_shift | 2 px reflect-cropped source with diagonal shift blur and brightness 1.05. |

`matte_luma_zoom` sets `use_matte=true` and requires `--effect-input matte=<image>`.

## Caps, approximations and omitted shared controls

- **Blur Res** is a clean-room sampling-count approximation (12/8/4 path samples); it does not render a separate half/quarter-resolution buffer and upsample.
- **Trajectory** is a fixed sample average along linearly interpolated From/To parameters (Z, rotation, shift) with linear exposure-bias weights; Boris FX's exact sample distribution, subpixel reconstruction and exposure model are not published. Very different From/To rotation angles are handled by linear angle interpolation and incremental rotation (accurate for the clean-room model).
- **Z Dist** capped at 100 (docs 0.001 or greater); Rotate capped at ±3600 degrees (docs any); Brightness capped at 8; crop values capped at 1024 px and clipped to frame.
- **Wrap No** treats out-of-frame samples as transparent (premultiplied zero) rather than opaque black; with Normal opacity the exposed borders are transparent, matching the crop documentation ("exposed borders will be transparent").
- **Mixed Wrap X/Y or active Crop** uses manual coordinate wrapping with clamped bilinear sampling; with Subpixel on, the wrapped coordinate is clamped into the rectangle, so repeat/reflect blending across a crop/frame border can differ by up to one pixel from an ideal periodic bilinear filter. Single wrap mode without crop uses the built-in repeat/mirror sampler.
- **Crop** is implemented as an active source rectangle; with Tile/Reflect the source is wrapped inside the cropped rectangle to fill the frame.
- **Matte** blending is done in premultiplied output space; the unblurred source follows the same Opacity/Mono rules and is not brightness-scaled.
- **Blur Matte** capped at 100 px, fixed 5-tap separable Gaussian approximation.
- **Sapphire shared controls** not implemented: Load/Save Preset, Mocha mask/tracking, host OCIO, motion blur supersampling, pixel-aspect and GPU controls, and the five AE-only Show widget toggles. `use_matte` is a NinoCut integration control (Sapphire Matte defaults to None; DSL v3 cannot detect a missing optional input).
- Deterministic f32 per pixel; passes are rgba32f, final output RGBA8.

## Fuel and performance

- Passes: 3 mask passes + shader (4 of 8). When `use_matte` is off, mask passes do no sampling. When on, matte extraction adds 1-4 reads and each blur pass adds 5 single-channel bilinear taps (1 tap when Blur Matte = 0).
- Main shader cost: `N` path samples x 4 channel samplings per pixel (Full 12, Half 8, Quarter 4), bilinear when Subpixel is on and nearest when off; manual wrap/crop adds coordinate mapping branches per sample.
- Verified 64x64 renders for default and all presets inside the SDK 1.8.0 budget (200M + 1024/pixel, capped 2B) on both the flat test project and a patterned 64x64 image source. Measured limits: Full/Subpixel-on defaults exhaust the budget at 256x256 (267M) and above; Quarter Blur Res also exhausted 512x512. For high resolution use smaller frames or design lighter trajectories; the fuel formula does not scale linearly with sample count once pass/branch overhead dominates.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_blurmotion' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_blurmotion' --out 'D:\fx\ninocut-fx-test\wave180\sapphire_blurmotion\plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/sapphire/ae/blurmotion/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/documentation/sapphire/ae/summary-index/

License MIT. Clean-room NinoCut DSL v3 implementation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
