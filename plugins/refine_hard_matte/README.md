# Refine Hard Matte

NinoCut MainFX effect `com.themikudev.mainfx.refine_hard_matte` (clean-room remake of After Effects 27.0.1 Matte -> Refine Hard Matte, formerly Refine Matte; catalog `fx-native-refine-hard-matte`).

Refine Hard Matte is the standalone matte-refinement effect for improving mattes created with tools other than Roto Brush. Adobe documents it as performing the same edge refinements as the Fine-tune Roto Brush properties, and as sharing most properties with Refine Soft Matte (which applies edge refinement to the entire matte at a constant width). The refinement relies on colour information even in fully transparent areas; because NinoCut's plugin ABI receives premultiplied RGBA8, fully transparent pixels carry no colour, so NinoCut's decontamination pulls foreground colour from nearby opaque pixels instead.

## After Effects reference

- After Effects 27.0.1 -> Matte -> Refine Hard Matte (formerly Refine Matte in CS6; catalog `fx-native-refine-hard-matte`).
- Documented controls: **Feather** (default 2.0 for new CC 12.0 instances; replaced Smooth, old equivalent = value * 2.71), **Contrast** (replaced old Feather with inverted values), **Shift Edge** (replaced Choke with inverted values), **Reduce Chatter** (default 50% in the standalone Refine Hard Matte effect; current 27.0.1 default undocumented), and the CS6-era/legacy properties **Use Motion Blur**, **Decontaminate Edge Colors**, **Extend Where Smoothed** (functional only when Reduce Chatter > 0 and Decontaminate Edge Colors is selected), **Increase Decontamination Radius** (pixels) and **View Decontamination Map** (pixels to be cleaned shown in white).
- Adobe states Reduce Chatter uses a different underlying algorithm in Refine Hard Matte than in Refine Soft Matte, and that Reduce Chatter sets the current frame's weight in a weighted average across adjacent frames (0 considers only the current frame).
- Effect list flags: 8/16/32-bpc support, multi-frame rendering Y, GPU not flagged. Adobe does not publish numeric ranges, defaults for most controls, or the internal algorithms. The current Matte effects page has no Refine Hard Matte section.

## NinoCut clean-room model and formulas

Input is premultiplied RGBA8 (RGB = P, alpha = a). All work happens on the alpha matte; RGB is carried along as straight colour recovered from the premultiplied source and re-premultiplied at the end.

1. **Feather** (range 0..20 px, default 2.0): separable 5-tap Gaussian blur of the source alpha, horizontal pass `hm_feather_h` then vertical pass `hm_feather_v` (rgba32f). For radius r >= 0.25: step `st = max(1, r/2)`, taps `d = k*st` for k = -2..2 with weight `exp(-0.5*d^2/r^2)`, normalised by the weight sum. r < 0.25 copies alpha. Bilinear sampling, edge clamp; 5 alpha taps per axis pass = 10 taps.
2. **Use Motion Blur** (default off): NinoCut has no motion-vector input, so this clean-room approximation applies a 5-tap directional box blur of the feathered alpha in pass `hm_motion` along `(cos(motion_blur_angle), sin(motion_blur_angle))` across +/- `motion_blur_length/2` pixels (length < 0.5 px or off = plain copy). Angle default 0 degrees (horizontal), length default 6 px (range 0..50).
3. **Shift Edge** (-100..100%, default 0): signed displacement `s = shift_edge/100 * 10` pixels. Positive values expand the matte outward, negative values contract it (matching the documented Refine Soft Matte convention: positive expands, negative contracts; legacy Choke was inverted). The alpha field is sampled at `(x + ux*s, y + uy*s)` where `(ux, uy)` is the normalised central-difference gradient of the feathered/motion-blurred alpha; flat areas (gradient length <= 0.0001) are unchanged. Shift 0 skips the gradient taps entirely.
4. **Reduce Chatter** (0..100%, default 50.0): neighbour mattes are the raw previous/next frame alpha at the same pixel (`prev_a`, `next_a`, declared optional `previous` / `next` frame inputs). If neither neighbour is available or both are 0 at the pixel (single-frame renders, input images, sequence boundaries), only the current frame is used. Otherwise the total neighbour weight is `w = 0.5 * reduce_chatter/100` (max 0.5 at 100%): current matte gets weight `1 - w`, and the neighbour average (mean of both when both are present, the single present neighbour otherwise) gets weight `w`. At 0% only the current frame is considered, as documented.
5. **Contrast** (-100..100%, default 0): gain `g = 1 + contrast/50` for contrast >= 0 and `g = max(0.05, 1 + contrast/100)` for contrast < 0; refined alpha `A = clamp(0.5 + (a_t - 0.5) * g, 0, 1)`. Positive values increase edge contrast/tighten the boundary; 0 is identity.
6. **Decontaminate Edge Colors** (default off): strength map `M = (decontamination_amount/100) * clamp(6 * A * (1 - A), 0, 1)` (1 at A = 0.5, 0 at A = 0 or 1). With Extend Where Smoothed on, Reduce Chatter > 0 and temporal neighbours available, `M = clamp(M + (1 - M) * w * move, 0, 1)` where `move = clamp(|prev_a - a_t| + |next_a - a_t|, 0, 1)` and `w` is the temporal neighbour weight from step 4. Decontamination samples the source at a 4-tap axis ring `(x +/- R, y), (x, y +/- R)` with `R = clamp(max(1, feather + (use_motion_blur ? motion_blur_length/4 : 0)) + increase_decontamination_radius, 1, 40)`. Neighbour straight colours are combined as `D = sum(P_i * a_i) / sum(a_i^2)` (alpha-squared weighted foreground average; 0 when the weight sum <= 0.0001). Straight output colour is `mix(own_straight, clamp(D, 0, 1), M)`; fully transparent pixels keep own straight colour 0 unless `M > 0`.
7. **Output**: in normal view RGB = straight_out * A, alpha = A (premultiplied RGBA8, clamp 0..1). **View Decontamination Map** on: opaque grayscale `(M, M, M, 1)` (white = pixels cleaned, black = untouched), independent of whether decontamination is enabled.

### Worked examples

- Opaque flat region (a = 1): feather leaves a = 1, gradient = 0, shift/contrast leave A = 1, RGB unchanged (decontamination map 0).
- Transparent region (a = 0, P = 0): A = 0, output RGBA = (0,0,0,0).
- Straight edge a = 0.5 with feather 0, shift 0, contrast 0: A = 0.5; with Shift Edge +50% the matte expands by 5 px along the gradient; with Contrast +50% (gain 2) A = 0.5 unchanged at 0.5, 0.25 -> 0, 0.75 -> 1.
- Green-screen hair edge (a = 0.4, straight colour green-contaminated): with Decontaminate Edge Colors on, M = clamp(6*0.4*0.6, 0, 1) * amount = 1.0 at 100%, so the edge RGB becomes the alpha-squared average of foreground colours on the 4-tap ring, re-premultiplied by A.

### Alpha, colour and limits

- Input and output are premultiplied RGBA8; alpha is the matte. The plugin never invents transparency in opaque regions except through feather/shift/contrast/chatter on the matte.
- Feather, smooth and directional kernels are bilinear with edge clamp; every loop is fixed-bound. Default runtime: 10 alpha feather taps + 1 copy tap + 1 centre + 5 gradient/shift taps only when Shift Edge != 0 + 2 neighbour alpha taps + 1 source + 16 channel taps (4 ring taps x RGBA) only when decontamination applies; Use Motion Blur adds 4 taps (5-tap line). Typical default ~15-19 taps/px, fully enabled up to ~40 channel-samples/px, well inside the 200M fuel budget at 64x64 and capped for any resolution.
- **Approximations / NinoCut choices** (undocumented in Adobe sources): feather Gaussian formula and 20 px cap; contrast gain formula and -100..100% range; Shift Edge = 10 px at 100% and gradient-normal displacement; chatter neighbour blend with 0.5 max neighbour weight; motion blur as explicit angle/length directional blur because NinoCut has no motion vectors; decontamination uses a 4-tap alpha-squared ring average and a smooth edge mask; decontamination reconstructs colour only from neighbouring visible pixels because premultiplied RGBA8 transparent pixels carry no colour. Defaults not documented by Adobe are chosen neutral: contrast 0, shift_edge 0, use_motion_blur off, decontaminate_edge_colors off, extend_where_smoothed off, increase_decontamination_radius 0, view_decontamination_map off, motion_blur_length 6, motion_blur_angle 0, decontamination_amount 100%.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| feather | float | 2 | 0..20 (pixels) | Separable 5-tap Gaussian alpha blur (step max(1, feather/2), sigma = feather). Documented AE default 2.0. |
| contrast | float | 0 | -100..100 (percent) | Edge contrast gain around alpha 0.5; positive tightens the boundary, 0 is neutral. |
| shift_edge | float | 0 | -100..100 (percent) | Moves the edge along the alpha gradient normal; positive expands, negative contracts; 100% = 10 px. |
| reduce_chatter | float | 50 | 0..100 (percent) | Temporal stability weight against raw previous/next-frame mattes; 0 = current frame only. Documented default 50%. |
| use_motion_blur | bool | false | bool | Enables the clean-room 5-tap directional blur of the feathered matte. |
| motion_blur_length | float | 6 | 0..50 (pixels) | Length of the clean-room directional matte blur (no-op below 0.5 px). |
| motion_blur_angle | float | 0 | -180..180 (degrees) | Direction of the clean-room matte blur (0 = horizontal). |
| decontaminate_edge_colors | bool | false | bool | Replaces edge straight RGB with nearby foreground colour via a 4-tap axis ring. |
| decontamination_amount | float | 100 | 0..100 (percent) | Strength of edge colour replacement. |
| extend_where_smoothed | bool | false | bool | Extends decontamination to edges moved by chatter reduction (requires Reduce Chatter > 0 and Decontaminate Edge Colors). |
| increase_decontamination_radius | float | 0 | 0..20 (pixels) | Adds pixels to the decontamination ring radius (total clamped 1..40 px). |
| view_decontamination_map | bool | false | bool | Outputs the opaque grayscale decontamination strength map (white = cleaned pixels). |

## Presets

| Preset | Description |
| --- | --- |
| `soft_edge` | Wide 6 px feather with slightly reduced contrast (-10). |
| `crisp_edge` | 1.5 px feather, +40 contrast and -10% Shift Edge to tighten the matte. |
| `expand_matte` | Feather 2, contrast 20, Shift Edge +25% to expand by ~2.5 px. |
| `decontaminate` | Feather 3, contrast 10, full edge-colour decontamination at 100%. |
| `chatter_stable` | Reduce Chatter 80%, Extend Where Smoothed and Decontaminate Edge Colors enabled. |
| `motion_blur_edge` | Feather 1.5 with Use Motion Blur, 8 px horizontal directional blur. |
| `clean_map_view` | Feather 3, View Decontamination Map on (opaque grayscale cleaning map). |

## Inputs and output

- Implicit input `source` (RGBA8 premultiplied).
- Optional declared inputs `previous` / `next` (roles `previous_frame` / `next_frame`), auto-filled from a sequence render, unavailable frames sample as 0 and are ignored by Reduce Chatter.
- Output: RGBA8, same dimensions.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\refine_hard_matte' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\refine_hard_matte' --json
```

License MIT. Original NinoCut DSL v3 clean-room implementation.
