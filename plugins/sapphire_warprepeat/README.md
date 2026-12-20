# WarpRepeat

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_warprepeat`. Clean-room remake of Boris FX Sapphire 2027 "WarpRepeat" (`S_WarpRepeat`, Warps & Shake / Distort) from public documentation; no vendor source was copied. Output is premultiplied `rgba8`, same dimensions.

## Documented behavior

The input image is sampled several times along the path between the **From** and **To** transformations (zoom distance, rotation, translation), producing repeating/trailing warped echoes.

- **Steps** (docs 2..100, default 3): number of samples along the From->To path; more steps cost more time.
- **Center** (default [0 0]): center of rotation/zooming relative to the frame center.
- **From Z Dist** (1.5), **From Rotate** (0 deg), **From Shift** ([0 0]); **To Z Dist** (1), **To Rotate** (0 deg), **To Shift** ([0 0]).
- **Warp Amount** (default 1, 0 or greater): scales both transforms; 0 leaves the image unchanged.
- **Exposure Bias** (0..1, default 0.5): 0 = more exposure at the From end, 0.5 = equal, 1 = more at the To end.
- **Wrap X / Wrap Y** (No/Tile/Reflect, default No/No), **Filter** (checkbox, default off).
- **Blur Matte** (0), **Invert Matte** (off), **Matte Use** (Luma/Alpha), **Apply Mask** (Post-effect/Pre-effect), **Opacity** (All Opaque/Normal/As Premult).
- **Crop Top/Bottom/Left/Right** (0 or greater, pixels): crop the input; exposed borders transparent with Wrap No, wrapped with Tile/Reflect.

## Clean-room math (approximations documented)

- **Step cap**: Steps is clamped to **2..12** in the shader and manifest (docs allow up to 100; NinoCut caps at 12 to bound multi-tap fuel). Step fractions `t = i/(steps-1)` include both endpoints (From at t=0, To at t=1).
- **Transform path**: effective From/To values are attenuated by Warp Amount: Z Dist -> `z^WarpAmount`, Rotate and Shift -> `value*WarpAmount`. At fraction t, Z Dist is interpolated geometrically `z(t) = fz*(tz/fz)^t`, Rotate and Shift linearly. Angles always interpolate linearly (as documented, very different From/To angles are approximate).
- **Inverse mapping** for pixel `p`: `zc = frame_center + Center*width` (clamped +/-8 widths); `q = zc + R(+rot(t))*(p-zc)*z(t) - shift(t)*width` (clockwise-positive rotation, Z Dist >1 zooms out, shift in frame widths). Crop is applied as a local sampling box of the cropped source; Wrap X/Y map local coordinates inside that box (Tile and Reflect handled manually, No rejects outside coordinates before sampling).
- **Sampling**: each step takes one source sample (4 channel lookups) with Filter off = nearest (filter 0) or Filter on = bilinear (filter 1) inside the cropped box. "Filter" is a clean-room bilinear approximation; there is no adaptive/mip filtering.
- **Exposure weights**: `w(t) = exp(4*(Exposure Bias - 0.5)*(t - 0.5))`, normalized by the sum of weights. Bias 0.5 gives equal weights; 0 weights the From end more; 1 weights the To end more. Overall average brightness stays normalized to the unweighted mean.
- **Matte/Apply Mask**: gated by `input_available("matte")` (missing input is ignored). Post-effect (default): `out = mix(Source(x,y), Result, matte(x,y))` with optional Blur Matte approximated by a fixed 5-tap cross Gaussian (sigma = Blur Matte*0.5*min(w,h)). Pre-effect: each tap is multiplied by a **single-tap** mask sampled at that tap's source coordinate (no blur; approximation). Luma = Rec.709, Alpha = alpha; Invert Matte uses 1-m.
- **Opacity**: All Opaque forces alpha 1; Normal and As Premult both process the stored premultiplied RGBA identically.
- **Neutral early-out**: Warp Amount 0, or From and To both identity transforms with no crop and no pre-effect matte, returns the source with a single sample.
- Not implemented: Mocha suite, AE show-center/transform widgets, adaptive Filter quality beyond bilinear.

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| steps | int | 3 | 2..12 (docs 2..100, capped) | Number of path samples. |
| center | vec2 | [0,0] | frame-width offset (clamped +/-8) | Rotation/zoom center. |
| from_z_dist | float | 1.5 | 0.001..64 | From zoom distance (>1 zoom out). |
| from_rotate | float | 0 | -3600..3600 deg | From rotation (clockwise). |
| from_shift | vec2 | [0,0] | frame-width units | From translation. |
| to_z_dist | float | 1 | 0.001..64 | To zoom distance. |
| to_rotate | float | 0 | -3600..3600 deg | To rotation. |
| to_shift | vec2 | [0,0] | frame-width units | To translation. |
| warp_amount | float | 1 | 0..8 | Overall scale of both transforms (0 = unchanged). |
| exposure_bias | float | 0.5 | 0..1 | Exposure weighting along the path. |
| wrap_x | enum | "No" | No, Tile, Reflect | Horizontal access outside the cropped source. |
| wrap_y | enum | "No" | No, Tile, Reflect | Vertical access outside the cropped source. |
| filter | bool | false | bool | Off nearest, on bilinear resampling. |
| blur_matte | float | 0 | 0..8 | Post-effect matte blur (5-tap cross approximation). |
| invert_matte | bool | false | bool | Invert matte. |
| matte_use | enum | "Luma" | Luma, Alpha | Matte channel interpretation. |
| apply_mask | enum | "Post-effect" | Post-effect, Pre-effect | Mask after warping (mix with source) or pre-applied per tap. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling. |
| crop_top | float | 0 | 0..4096 px | Crop from top. |
| crop_bottom | float | 0 | 0..4096 px | Crop from bottom. |
| crop_left | float | 0 | 0..4096 px | Crop from left. |
| crop_right | float | 0 | 0..4096 px | Crop from right. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional Matte (`--effect-input matte=<image>`). Post-effect: white = result, black = source. Pre-effect: sampled per tap. Ignored when not supplied. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| default_echo | Documented defaults. | {} |
| spin_trail | Five steps with opposing rotations. | steps=5, from_rotate=-12, to_rotate=12, from_z_dist=1.4, to_z_dist=1 |
| shift_smear | Four-step horizontal directional smear. | steps=4, from_z_dist=1, to_z_dist=1, from_shift=[0.1,0], to_shift=[0,0] |
| zoom_rush | Four steps from Z 2.0 to 0.8 with From-weighted exposure. | steps=4, from_z_dist=2, to_z_dist=0.8, exposure_bias=0.3 |
| edge_fade_from | Far From zoom with To-weighted exposure. | steps=5, from_z_dist=1.8, to_z_dist=1, exposure_bias=0.8 |
| fast_three | Two-sample quick zoom/rotation repeat. | steps=2, from_z_dist=1.3, from_rotate=5, to_z_dist=1, to_rotate=0 |

## Fuel limits

- **Multi-tap cap**: at most **12 steps** per pixel, each step sampling 4 channels once (nearest or bilinear). Default is 3 steps (12 channel samples/pixel). HD renders at 12 steps are the heaviest case but remain linear in pixel count.
- Neutral early-out reduces identity/source renders to one sample per channel. Out-of-box taps (Wrap No / crop) are skipped without sampling.
- Optional matte adds 1 sample (Blur Matte 0) or up to 5 nearest taps + 4 source samples (Post-effect), or 1 nearest mask sample per tap + 4 source samples (Pre-effect).
