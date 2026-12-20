# BCC Matte Choker

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_matte_choker` (BCC Key and Blend remake, catalog slug `bcc_matte_choker`, type effect).

## Clean-room note and fuel

BCC Matte Choker (Continuum 2027, BCC Key and Blend category) processes the source alpha channel with an iterative technique: one stage is applied, then a second stage to the first stage's output, repeated for the chosen Iterations. Public documentation lists 14 controls/notes in 2 groups: Iterations, Blur Quality (Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest, Pyramid, Pyramid Smoother), View Matte, Region of Interest Top-Left, Region of Interest Bot-Right and Region Blend. The vendor does not publish the stage blur, threshold math, numeric defaults or ranges. This plugin is a clean-room iterative choker built from compact 5-tap cross kernels, a soft threshold and a region gate; every constant, bound and preset is a clean-room choice. No vendor code, presets or assets were used.

Fuel: at most 6 stages (5 passes + final shader) x 5 taps = 30 single-channel alpha taps per pixel, plus a few shader taps (source RGB/A, optional matte alpha). Inactive stages copy only the center tap (1 tap), so iterations 1..5 cost proportionally less. The final shader reads source once for alpha/RGB and the last pass once; the worst case (6 iterations, Gaussian Highest) is 30 bilinear + 1 nearest pass taps plus ~6 shader taps, so the worst case (~37 taps/reads per pixel) is below the suite's 72-read reference workload and stays well within the host fuel formula min(2,000,000,000, 200,000,000 + 1024 * width * height) at any resolution. For maximum speed use Pyramid (nearest taps, radius 1).

## Behavior and formulas

1. **Input matte**: the alpha of the optional `matte` input when supplied, otherwise the source alpha.
2. **Blur Quality kernel**: every stage uses a 5-tap cross within one pass: `blur = wc*center + wa*(left + right + up + down)` with `wa = (1 - wc)/4` and radius `r`. Mapping (enum index 0..6): Pyramid r=1.0, wc=0.40, nearest filter; Pyramid Smoother r=1.4, wc=0.44, bilinear; Gaussian Low r=1.0, wc=0.36; Gaussian Medium r=1.6, wc=0.32; Gaussian High r=2.2, wc=0.28; Gaussian Higher r=2.8, wc=0.24; Gaussian Highest r=3.4, wc=0.20 (all Gaussian entries bilinear).
3. **Stage level and ramp**: `lev = clamp(0.5 + choke / (4 * max(r, 1)), 0, 1)`; `hw = 0.5 * gray_level_softness/100`; `lo = clamp(lev - hw, 0, 1)`, `hi = clamp(lev + hw, 0, 1)`. If `hi > lo + 0.0001`: `out = clamp((blur - lo) / (hi - lo), 0, 1)`; else hard step `out = blur > lev ? 1 : 0`. Positive Choke raises lev (chokes/shrinks the matte), negative Choke spreads it. Clamped lo/hi keep uniform black at 0 and uniform white at 1.
4. **Iterations**: stage N is active when `iterations >= N` (passes `bmtc_p1`..`bmtc_p5` for stages 1..5, stage 6 in the shader). Inactive stages and inactive stage 6 copy the previous matte, so 1..6 iterations produce exactly 1..6 active stages.
5. **Region of Interest**: normalized corners (clamped, min/max ordered). Signed distance `d` of the pixel center from the nearest rectangle edge inside the region; `feather = region_blend/100 * 0.5 * min(region width, region height)`. Region mask = 1 for `d >= 0` when feather is 0, else `smoothstep(0, feather, d)`; outside the rectangle mask = 0 and the original input matte is restored. `final_matte = mix(original_matte, adjusted_matte, region_mask)`.
6. **View Matte**: on = opaque grayscale `final_matte` (alpha 1). Off = source straight RGB premultiplied by `final_matte`, then mixed toward the original premultiplied source (and source alpha) by `mix_with_original/100`.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| iterations | int | 3 | 1..6 (stages) | Choker | Number of blur + soft-threshold stages; stages 1..5 run in passes, stage 6 in the final shader; inactive stages copy. |
| blur_quality | enum | "Pyramid" | Pyramid, Pyramid Smoother, Gaussian Low, Gaussian Medium, Gaussian High, Gaussian Higher, Gaussian Highest | Choker | 5-tap cross kernel: radius 1.0/1.4/1.0/1.6/2.2/2.8/3.4 px; center weight 0.40/0.44/0.36/0.32/0.28/0.24/0.20; Pyramid uses nearest taps, all others bilinear. |
| choke | float | 1 | -10..10 (pixels per iteration) | Choker | Per-iteration choke (positive chokes/shrinks, negative spreads/expands); threshold lev = clamp(0.5 + choke/(4*max(r,1)), 0, 1). |
| gray_level_softness | float | 50 | 0..100 (%) | Choker | Threshold softness: 0 = hard binary step, 100 = full linear ramp lev-0.5..lev+0.5 clamped to 0..1. |
| view_matte | bool | false | bool | Choker | Output the adjusted matte as opaque black-and-white (white = opaque). |
| region_of_interest_top_left | vec2 | [0,0] | vec2 | Region | Upper-left corner of the adjustment rectangle in normalized frame coordinates (0..1). |
| region_of_interest_bot_right | vec2 | [1,1] | vec2 | Region | Bottom-right corner of the adjustment rectangle in normalized frame coordinates (0..1). |
| region_blend | float | 0 | 0..100 (%) | Region | Inward feather width = value/100 * 0.5 * min(region width, region height) in frame fractions; 0 = hard rectangle. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends the matted result back toward the original source (100 = original untouched); ignored by View Matte. |

## Presets

| Preset | Description |
| --- | --- |
| gentle_two_pass | 2 stages, Pyramid, +1 px choke, 45% softness. |
| fill_holes_spread | 3 stages, Pyramid Smoother, -1.5 px spread per stage, 50% softness. |
| gaussian_smooth_edges | 3 stages, Gaussian Medium, choke 0, 100% softness (repeated alpha blur). |
| tighten_hard_matte | 2 stages, Gaussian Low, +2 px choke, 15% softness. |
| high_quality_choke | 4 stages, Gaussian High, +1 px choke, 50% softness. |
| roi_matte_inspect | 2 stages, Pyramid, +1.5 px choke, View Matte, ROI left half [0,0]..[0.5,1], 20% region blend. |
| six_iterations_max | 6 stages, Gaussian Highest, -1 px spread per stage, 60% softness. |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`). When present, the matte input's alpha replaces the source alpha as choker input and is restored outside the region. Output is `rgba8`, `dimensions: same`, premultiplied RGBA.

## Caps, approximations, and fuel

- **Compact blur kernels**: the vendor's Gaussian/Pyramid quality options are internal; here all seven map to a single 5-tap cross with increasing radius and decreasing center weight. Larger Gaussian levels approximate wider Gaussian blurs with bilinear taps rather than true 2D kernels of 9/13/21 taps; this keeps every stage to 5 taps and the whole effect within fuel limits.
- **Iterations cap**: 1..6 stages (documented range not stated by the vendor; NinoCut caps at 6). Stage 6 lives in the final shader; no more stages are possible without exceeding the 8-pass budget.
- **Choke/softness are clean-room controls**: classic BCC Matte Choker documentation lists only Iterations, Blur Quality, View Matte and ROI. `choke`, `gray_level_softness`, optional `matte` input and `mix_with_original` are NinoCut practical extensions required to drive the iterative stage thresholds; defaults/bounds/presets are clean-room.
- **Region**: corners are normalized frame coordinates; region mask uses the pixel center and inward feathering. Outside the rectangle the input matte is kept, then View Matte/re-premultiply runs on the combined matte.
- **Fuel**: worst case 30 pass taps (6 stages x 5 taps) + ~7 shader taps per pixel, no loops; early-outs skip taps in inactive stages (center tap only).
