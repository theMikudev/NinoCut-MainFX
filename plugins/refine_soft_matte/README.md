# Refine Soft Matte

NinoCut MainFX effect `com.themikudev.mainfx.refine_soft_matte` (clean-room remake of After Effects 27.0.1 Matte -> Refine Soft Matte; catalog `fx-native-refine-soft-matte`).

Refine Soft Matte fine-tunes mattes, especially keyed footage such as green screen where edge quality is critical; Adobe notes it is commonly applied after keying effects such as Keylight to enhance matte edges and remove edge artifacts such as colour spill or noise. It performs the same edge refinements as the Refine Edge Matte properties in Roto Brush & Refine Edge, but applies them to the entire matte at a constant width around the whole matte instead of only inside Refine Edge stroke regions. Refinement relies on colour information even in fully transparent areas; NinoCut's premultiplied RGBA8 input carries no colour at alpha 0, so decontamination pulls nearby foreground colour from visible pixels.

## After Effects reference

- After Effects 27.0.1 -> Matte -> Refine Soft Matte (catalog `fx-native-refine-soft-matte`).
- Documented controls: **Calculate Edge Details** (automatic soft-edge detection; computes semi-transparent edges and pulls out fine details in the edge region), **Additional Edge Radius** (pixels; how far beyond the original edge the software analyzes), **View Edge Region** (shows the analyzed region; 2013 article describes a yellow band), **Smooth**, **Feather** (default 0.0 for new CC 12.0 instances; old equivalent = value * 2.71), **Contrast** (replaced old Feather with inverted values), **Shift Edge** (positive expands the matte, negative contracts; replaced Choke inverted), **Chatter Reduction** (2013 options Off, More Detailed, Smoother (Slower), Off default; Reduce Chatter defaults to 50%), **More Motion Blur**, **Decontaminate Edge Colors**, **Decontamination: Amount**, **Decontamination: Extend Where Smoothed**, **Decontamination: Increase Radius**, **Decontamination: View Map**.
- Adobe states identically named properties (specifically Reduce Chatter) use a different underlying algorithm in Refine Soft Matte than in Refine Hard Matte. Effect list flags: 8/16/32-bpc, multi-frame rendering Y, GPU not flagged. Adobe does not publish numeric ranges, most defaults, or the algorithms.

## NinoCut clean-room model and formulas

Input is premultiplied RGBA8 (RGB = P, alpha = a). Work is on alpha; straight RGB is recovered from the premultiplied source and re-premultiplied at the end.

1. **Smooth** (0..10 px, default 0): separable 3-tap Gaussian alpha blur (`sm_smooth_h`, `sm_smooth_v`) with taps at 0, -s, +s and weights `1, e^-0.5, e^-0.5` normalised; s = smooth, sigma = smooth. s < 0.25 copies alpha.
2. **Feather** (0..20 px, default 0.0): the same 3-tap Gaussian blur (`sm_feather_h`, `sm_feather_v`) applied after Smooth with radius = feather.
3. **More Motion Blur** (default off): clean-room substitute for AE motion vectors. Pass `sm_mb` applies a 5-tap directional box blur of the smoothed/feathered alpha along `(cos(motion_blur_angle), sin(motion_blur_angle))` over +/- `motion_blur_length/2` pixels (default length 6 px, angle 0 degrees; off or length < 0.5 px copies alpha).
4. **Constant-width edge region**: let `B` be the field from step 3. Analysis radius `R = clamp(1 + feather + smooth + additional_edge_radius, 1, 36)` px. Probes are `B` at the pixel and at `(x +/- R, y), (x, y +/- R)` (4 bilinear taps). Let `range = max(probes) - min(probes)`. Region mask `region = max(smoothstep(0.02, 0.25, range), clamp(4*B*(1-B), 0, 1) * smoothstep(0.004, 0.03, range))`: the first term marks pixels within R of any alpha boundary, the second adds genuinely soft/semi-transparent edges while rejecting flat uniform alpha.
5. **Shift Edge** (-100..100%, default 0): displacement `s = shift_edge/100 * 10` px sampled along the normalised field gradient `u = grad(B)/|grad(B)|` (central differences, 4 taps only when shift != 0): `A_shift(x, y) = B(x + ux*s, y + uy*s)`; positive expands, negative contracts; flat areas are unchanged.
6. **Calculate Edge Details** (default off): at the shifted sampling position, detail `D = source_alpha(x + sx, y + sy) - A_shift`; with the flag on, `A_d = clamp(A_shift + D * (1 + semi), 0, 1)` where `semi = clamp(4*A_shift*(1-A_shift), 0, 1)` (up to 2x high-pass detail on semi-transparent/soft-edge pixels, preserving motion-blur and hair detail; flat areas have D = 0).
7. **Chatter Reduction**: enum mode Off (default) / More Detailed / Smoother (Slower) plus **Reduce Chatter** (0..100%, default 50%). Off ignores neighbour frames. Otherwise mode factor `mf = 0.6` (More Detailed) or `1.0` (Smoother (Slower)), neighbour weight `w = 0.5 * reduce_chatter/100 * mf`, availability check on raw previous/next-frame alpha (`prev_a`, `next_a`; neighbours that are 0/unavailable are ignored): current refined matte gets weight `1 - w`, the neighbour average (mean when both present, the present one otherwise) gets weight `w`. This differs from Refine Hard Matte (mode-based weight factor and no Smoother/Detailed distinction there), reflecting Adobe's note that the algorithms differ.
8. **Contrast** (-100..100%, default 0): `A = clamp(0.5 + (A_c - 0.5) * g, 0, 1)`, `g = 1 + contrast/50` (positive) or `max(0.05, 1 + contrast/100)` (negative).
9. **Decontamination**: strength map `M = (decontamination_amount/100) * clamp(6*A*(1-A), 0, 1) * region`. With Extend Where Smoothed on, Chatter Reduction not Off, neighbour available and w > 0: `M = clamp(M + (1 - M) * w * move, 0, 1)`, `move = clamp(|prev_a - A_d| + |next_a - A_d|, 0, 1)`. When Decontaminate Edge Colors is on and M > 0.001, a 4-tap axis ring `(x +/- Rc, y), (x, y +/- Rc)` of the source is sampled with `Rc = clamp(max(1, feather + smooth + (more_motion_blur ? motion_blur_length/4 : 0)) + increase_radius, 1, 40)`. Neighbour foreground colour `Dc = sum(P_i * a_i) / sum(a_i^2)` (0 if weight sum <= 0.0001); straight RGB becomes `mix(own_straight, clamp(Dc, 0, 1), M)`.
10. **Output**: normal view `RGB = straight_out * A`, `alpha = A` (premultiplied RGBA8). **View Map** on: opaque grayscale `(M, M, M, 1)` (white = pixels cleaned). Else **View Edge Region** on: opaque preview of the refined matte with the detected region tinted yellow by `region * 0.85`: `r = mix(A, 1, band), g = mix(A, 0.85, band), b = mix(A, 0, band), a = 1`.

### Worked examples

- Neutral defaults (smooth 0, feather 0, contrast 0, shift 0, Calculate Edge Details off, Chatter Off): A equals source alpha except for edge-region/decontamination previews being off; RGB is re-premultiplied by the same alpha.
- Sharp edge at alpha 0.5 with Additional Edge Radius 8: region = 1 within 8 px of the edge, so decontamination and View Edge Region act across a constant 8 px band.
- Soft ramp (alpha 0..1 over 40 px): range across +/- R probes is non-zero, semi term is active, Calculate Edge Details adds `D*(1+semi)` back to the blurred field to restore the semi-transparent ramp and fine detail.
- Hair edge (a = 0.3, green-contaminated straight colour), Feather 2, Decontaminate on, amount 100: M = clamp(6*0.3*0.7,0,1) * region * 1.0 in the band; RGB becomes the alpha-squared ring average re-premultiplied by A.

### Alpha, colour, limits and approximations

- Input/output premultiplied RGBA8, same dimensions. Decontamination reconstructs colour only from visible neighbours (premultiplied RGBA8 has no colour at alpha 0).
- Fixed-bound kernels. Default runtime taps: 5 copy taps (smooth/feather/mb passes) + 1 centre + 4 region probes + 2 neighbour alpha taps + 1 source = ~13 taps/px. Smooth/Feather enabled: 3 taps per axis pass (up to 12 + 1 copy). Shift adds 5 pass taps; More Motion Blur adds 4 taps (5-tap line); decontamination adds 16 channel taps (4 ring taps x RGBA). Typical presets ~13-25 taps/px, fully enabled up to ~40 channel-samples/px; capped well inside the 200M fuel budget at 64x64.
- **Clean-room choices** (undocumented by Adobe): 3-tap Gaussian blur definitions for Smooth/Feather, 10 px Shift Edge at 100%, gradient-normal shift, linear contrast around 0.5, constant-width region probe model, detail formula, mode-based chatter weights (0.6/1.0), explicit angle/length motion blur, 4-tap alpha-squared ring decontamination, yellow band preview. Defaults not documented by Adobe are neutral: Smooth 0, Feather 0.0 (documented), Contrast 0, Shift Edge 0, Calculate Edge Details off, Additional Edge Radius 0, Chatter Reduction Off (documented option), Reduce Chatter 50% (documented), More Motion Blur off, Decontaminate off, Amount 100%, Extend off, Increase Radius 0, views off.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| calculate_edge_details | bool | false | bool | Detect soft edges and add high-pass detail `D*(1+semi)` back to the blurred matte. |
| additional_edge_radius | float | 0 | 0..30 (pixels) | Extra constant-width edge analysis band beyond the base radius 1 + feather + smooth. |
| view_edge_region | bool | false | bool | Opaque preview of refined matte with yellow edge band. |
| smooth | float | 0 | 0..10 (pixels) | 3-tap Gaussian matte smoothing before feather. |
| feather | float | 0 | 0..20 (pixels) | 3-tap Gaussian matte feather (documented default 0.0). |
| contrast | float | 0 | -100..100 (percent) | Edge contrast gain around alpha 0.5. |
| shift_edge | float | 0 | -100..100 (percent) | Edge shift along gradient normal; positive expands, negative contracts; 100% = 10 px. |
| chatter_reduction | enum | "Off" | Off, More Detailed, Smoother (Slower) | Chatter reduction mode; controls neighbour weight factor (0 / 0.6 / 1.0). |
| reduce_chatter | float | 50 | 0..100 (percent) | Temporal stability amount (documented 50%); neighbour weight w = 0.5 * amount * mode factor. |
| more_motion_blur | bool | false | bool | Enables clean-room 5-tap directional blur of the matte. |
| motion_blur_length | float | 6 | 0..50 (pixels) | Length of the clean-room directional blur (no-op below 0.5 px). |
| motion_blur_angle | float | 0 | -180..180 (degrees) | Direction of the clean-room blur (0 = horizontal). |
| decontaminate_edge_colors | bool | false | bool | Replace edge straight RGB with alpha-squared foreground colour from a 4-tap ring. |
| decontamination_amount | float | 100 | 0..100 (percent) | Decontamination: Amount; strength of colour replacement. |
| extend_where_smoothed | bool | false | bool | Extend decontamination to edges moved by chatter reduction. |
| increase_radius | float | 0 | 0..20 (pixels) | Adds pixels to the decontamination ring radius (clamped 1..40 px). |
| view_map | bool | false | bool | Output opaque grayscale decontamination map (white = cleaned pixels). |

## Presets

| Preset | Description |
| --- | --- |
| `soft_hair` | Smooth 2, Feather 2, Calculate Edge Details, Additional Edge Radius 4 px, decontamination on. |
| `green_screen_clean` | Feather 1.5, Contrast 25, Shift Edge -8%, decontamination 100% with +2 px radius. |
| `motion_blur_keep` | Calculate Edge Details, More Motion Blur on (8 px horizontal), Feather 1. |
| `chatter_stable` | Smoother (Slower), Reduce Chatter 70%, Extend Where Smoothed, Smooth 1.5, decontamination. |
| `detail_preserve` | More Detailed chatter 40%, Calculate Edge Details, Smooth 1, Feather 1. |
| `view_clean_map` | Decontamination View Map with Additional Edge Radius 6 px. |
| `view_edge_band` | View Edge Region (yellow band) with Additional Edge Radius 8 px, Feather 2. |

## Inputs and output

- Implicit `source` (RGBA8 premultiplied).
- Optional `previous` / `next` frame inputs (auto-filled from sequence renders; unavailable frames sample as 0 and are ignored).
- Output: RGBA8, same dimensions.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\refine_soft_matte' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\refine_soft_matte' --json
```

License MIT. Original NinoCut DSL v3 clean-room implementation.
