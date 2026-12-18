# Remove Grain

NinoCut MainFX effect `com.themikudev.mainfx.remove_grain`, clean-room remake of After Effects 27.0.1 -> Noise & Grain -> Remove Grain (catalog `fx-native-remove-grain`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Remove Grain reduces unwanted visual noise and grain while preserving edges, fine detail and highlights better than a plain Gaussian blur or Median. Adobe documents the controls and their qualitative behavior (sample-based statistical estimation, Multichannel vs Single Channel filtering, temporal filtering, matte blending, color matching, masking, viewing modes and preview region) but publishes no numeric defaults, ranges, filters or formulas. Everything numeric below is the explicit clean-room NinoCut definition.

## Inputs

- `source` (implicit): current frame, RGBA8 premultiplied.
- `mask` (optional, role `matte`): masking layer image used when `mask_layer = Mask Input`. Sampled 1:1 at frame pixel coordinates (bilinear, clamp) and read as premultiplied luma `0.2126 R + 0.7152 G + 0.0722 B`. Sampling a missing optional input yields 0 (black).
- `previous_frame` / `next_frame` (optional, roles `previous_frame` / `next_frame`): neighbouring frames for Temporal Filtering. The CLI supplies them automatically during sequence renders; single-frame renders without them see zero alpha, which disables the neighbour contribution.

## Passes and formulas

The effect uses three `rgba32f` passes plus the final shader (4 of the 8 allowed pass slots).

### 1. Sampling and statistical noise estimate (shader)

Sample squares are positioned on normalized coordinates `(u_i, v_i)` for `i = 0..N-1`, `N = clamp(round(number_of_samples), 1, 8)`, with frame side `S = clamp(round(sample_size), 4, 64)` px and anchor `(ax, ay) = noise_sample_points`:

- **Automatic:** `u_i = fract(0.5 + (i + 0.5) * 0.7548776662 + (ax - 0.5))`, `v_i = fract(0.5 + (i + 0.5) * 0.5698402910 + (ay - 0.5))` (R2 low-discrepancy layout; the anchor shifts the whole layout).
- **Manual:** `u_i = fract(ax*0.998 + 0.001 + mod(i * 0.7548776662, 1) * 0.5)`, `v_i = fract(ay*0.998 + 0.001 + mod(i * 0.5698402910, 1) * 0.5)` (sample 0 is centered at the anchor; later samples follow an R2 offset spread up to +50% of the frame, wrapped).

Only the first `min(N, 4)` squares feed the noise estimate (capped loop, 4 iterations). For each square, the 2x2 high-pass quad top-left pixel is `(floor(u_i*width + (hx - 0.5)*(S - 2) - 0.5), floor(v_i*height + (hy - 0.5)*(S - 2) - 0.5))` clamped to `[0, width-2] x [0, height-2]`, where `hx, hy` are deterministic `hash3` values of `(i, anchor)`. The quad reads four nearest source pixels, computes Rec.709 luminance `Y = 0.2126R + 0.7152G + 0.0722B` (premultiplied) and the checkerboard high-pass `hp = (Y00 + Y11 - Y10 - Y01) * 0.5`. The luminance noise estimate is `rms = sqrt(mean(hp^2))` over the analysed quads (0 when `noise_reduction = 0`, skipping the sampling loop).

**Auto gain:** `auto_gain = clamp(0.25 + 18 * rms, 0.25, 1)`. Clean content (rms ~ 0) is denoised at 25% of the requested strength to preserve detail; visible grain (rms >= ~0.0417, about 10.6/255) gets full strength.

### 2. Edge-preserving spatial filters (`rg_fine`, `rg_coarse`)

**Fine pass (`rg_fine`):** 3x3 nearest-neighbour bilateral filter over premultiplied RGBA with spatial weight `ws = exp(-0.5*(kx^2 + ky^2))` and range sigma `sigma_r = 0.07` (so `2*sigma_r^2 = 0.0098`):

- **Multichannel:** one shared colour distance `dl^2 = (dR)^2 + (dG)^2 + (dB)^2 + (dA)^2` gives `w = ws * exp(-dl^2 / 0.0098)`; RGB and alpha use the same normalized weights (cross-channel correlation).
- **Single Channel:** each channel `c` uses its own weight `w_c = ws * exp(-(d_c)^2 / 0.0098)` and its own normalized sum, so R, G, B and A are filtered independently.

Out-of-frame taps clamp to the border pixel (`sample_*` semantics).

**Coarse pass (`rg_coarse`):** the same bilateral filter applied to `rg_fine` with bilinear taps at offsets `(kx*s, ky*s)`, `kx, ky in {-1, 0, 1}`, where the step is `s = clamp(round(passes), 1, 3)` px. Effective reach is `1 + s` px (2 px for Passes 1, 3 px for Passes 2, 4 px for Passes 3 and 4; Passes 4 is capped to behave identically to 3, matching the documented "additional passes beyond the optimum have no effect" while bounding fuel).

### 3. Blend and fine tuning (shader)

- **Noise Size Bias `b = clamp(noise_size_bias, -100, 100)/100`:** base denoise `D = mix(F, C, 0.5 + 0.5*b)` where `F` is the fine result and `C` the coarse result. `b = -1` uses only the fine (small-radius) filter, leaving larger residual noise while removing small grains aggressively; `b = +1` uses only the coarse filter, leaving small noise while removing larger noise; 0 mixes both equally.
- **Clean Solid Areas:** local detail `detail = |S_r - D_r| + |S_g - D_g| + |S_b - D_b|` (premultiplied RGB difference between source and denoised). `solid = (1 - smoothstep(0.015, 0.06, detail)) * clamp(clean_solid_areas, 0, 100)/100`. `D = mix(D, C, solid)`: flat low-variation areas are pulled fully to the smoother coarse result at 100%, while detailed areas keep the bias-selected result.
- **Strength:** per channel `k_c = clamp(noise_reduction * auto_gain * channel_reduction_c, 0, 1)`, `c in {R, G, B}`; alpha uses `k_a = (k_r + k_g + k_b)/3`. Blended output `O_c = mix(S_c, D_c, k_c)`. `noise_reduction = 0` makes `k_c = 0` and leaves RGB/alpha as the source (temporal-only workflow).
- **Chroma Suppression `cs = clamp(chroma_suppression, 0, 100)/100` (Multichannel only):** `Y = 0.2126 O_r + 0.7152 O_g + 0.0722 O_b`; `O_c = Y + (O_c - Y) * (1 - cs)`. At 100% output chroma is removed (grayscale). Ignored when `mode = Single Channel`.
- **Texture `tx = clamp(texture, 0, 100)/100`:** `O_c = mix(O_c, S_c, tx)` on RGB (alpha is not textured). 100 returns the original RGB, passing all removed low-level noise/detail through; 0 keeps the fully denoised RGB.

### 4. Temporal Filtering (shader)

Active when `temporal_filtering` is true and `temporal_amount > 0`. Neighbour samples are taken nearest at the same pixel via `prev_*` / `next_*`. Motion difference is `d = (|S_r - N_r| + |S_g - N_g| + |S_b - N_b| + |S_a - N_a|)/4` on premultiplied RGBA. Tolerance `tau = 0.02 + 0.23 * clamp(temporal_motion_sensitivity, 0, 100)/100`. A neighbour contributes weight `w = 0.5 * (temporal_amount/100) * (1 - smoothstep(0.5*tau, tau, d))` when its alpha is `> 0.0001` (unavailable or transparent neighbours contribute 0). Final temporal output `O = (O + w_prev * P + w_next * N) / (1 + w_prev + w_next)` for premultiplied RGBA. With identical neighbours and Amount 100% at Motion Sensitivity 50% (`tau = 0.135`) each neighbour gets weight 0.5 for a 1:1:1 average. Lower Motion Sensitivity tightens `tau` so moving content is rejected earlier and streaks/blur around moving objects are reduced, as documented. Because only the current frame is spatially filtered, neighbour frames enter in their raw premultiplied form (clean-room approximation).

### 5. Unsharp Mask (shader)

Active when `unsharp_amount > 0`. `ua = clamp(unsharp_amount, 0, 500)/100`; `r = clamp(unsharp_radius, 0.1, 20)`; `tf = clamp(r, 0, 1)`, `tc = clamp(r - 1, 0, 1)`. Blur estimate `B = mix(mix(O, F, tf), C, tc * tf)` per RGB channel: radius `<= 1` mixes from the temporal/chroma/texture result toward the fine denoise pass, radius 1 uses the fine pass, radius 2+ uses the coarse pass. Detail `delta = O - B`; luminance difference `dl = |0.2126 delta_r + 0.7152 delta_g + 0.0722 delta_b|`; threshold `th = unsharp_threshold/255`; gate `g = smoothstep(th, th + 0.0039, dl)`. `O_c = O_c + ua * delta_c * g`. Alpha is unchanged. The threshold suppresses sharpening of tiny differences (noise) while larger detail differences are sharpened; radius above ~2 px is capped to the coarse blur scale.

### 6. Blending Matte, Color Matching and Mask (`rg_matte` + shader)

The colour-matching pass computes unpremultiplied source RGB (`S/a` when alpha > 0.00001, else 0) and compares it with `matching_color`:

- **RGB:** `d = sqrt(((dr)^2 + (dg)^2 + (db)^2) / 3)` (0..1).
- **Hue:** compares hue angle only. `d = min(|h1 - h2|, 1 - |h1 - h2|) * 2` for two chromatic colours (saturation >= 0.01); `d = 0` if both are achromatic; `d = 1` if exactly one is achromatic.
- **Chroma:** `d = |(max-min)_src - (max-min)_match|` (chroma magnitude difference, hue and luminance ignored).

With tolerance `T = clamp(matching_tolerance, 0, 100)/100` and softness `Sm = clamp(matching_softness, 0, 100)/100`: hard (`Sm = 0): `mc = (d <= T) ? 1 : 0`; soft: `mc = 1 - smoothstep(T, T + Sm, d)`. **Invert Match** replaces `mc` by `1 - mc` (matching-colour pixels then become black/processed regardless of Amount). If `mask_layer = Mask Input`, the mask value `mm` is premultiplied luma of the `mask` input and the matte is `Screen: m = mc + mm - mc*mm` or `Multiply: m = mc*mm`; with `None`, `m = mc`.

In the shader the raw matte (`rg_matte.r`) is optionally blurred when `blur_mat > 0` by a 5-tap cross (bilinear pass taps): `m_b = 0.4*m(0,0) + 0.15*(m(+b,0) + m(-b,0) + m(0,+b) + m(0,-b))` with `b = blur_mat` px. Finally `keep = clamp((amount/100) * m_b, 0, 1)` and `Final = mix(O, S, keep)` for premultiplied RGBA: black matte areas are always processed regardless of Amount; white matte areas stay original at Amount 100%; Amount 0 applies the effect at full strength everywhere.

### 7. Viewing Modes

- **Final Output:** `Final` as computed above.
- **Preview (default, matching AE's "Preview when applied"):** a rectangle centered at `preview_center * (width, height)` with size `preview_width x preview_height` px (default 200x200). Inside shows `Final`, outside shows the original source; with `preview_show_box` a 1 px outline in `preview_box_color` is drawn over the rectangle border. On frames no larger than the rectangle the whole frame is inside, so Preview equals Final Output. Preview is a display option only; it does not restrict or speed up computation.
- **Noise Samples:** source dimmed to 50% (`RGB * 0.5`), sample squares (up to 8) centered at `(u_i*width, v_i*height)` with side `S` px drawn as a 1 px outline in `sample_box_color` and an interior tint of 20% toward that color, all weighted by source alpha.
- **Blending Matte:** opaque grayscale of the blurred matte `m_b` (`r = g = b = m_b, a = 1`).

## Alpha, color, and edge handling

- All denoising, sharpening, temporal and texture math operates on premultiplied RGBA, so transparent regions stay transparent and no unpremultiplied color bleeds in; RGB is unpremultiplied only inside `rg_matte` for color matching. Output RGB is clamped to `[0, alpha]` and alpha to `[0, 1]`.
- Alpha is filtered with the fine/coarse passes, blended with the average RGB strength `k_a`, optionally temporally blended, and never sharpened by Unsharp Mask; Texture and Chroma Suppression do not alter alpha.
- Source and pass reads clamp to edge pixels; the mask input is sampled with bilinear filtering and clamp wrap.
- All noise/sample hashes are deterministic (`hash3` of pixel/sample indices and anchor), so results depend only on pixel coordinates, parameters and supplied frames (no clock or ambient randomness).

## Clean-room defaults and approximations vs After Effects

Adobe does not document numeric defaults or internal formulas. Chosen defaults: Noise Reduction 1.0 (0..2), Red/Green/Blue Noise Reduction 1.0 each, Passes 2 (1..4), Mode Multichannel, Chroma Suppression 0%, Texture 0%, Noise Size Bias 0, Clean Solid Areas 0%, Unsharp Mask Amount 0%, Threshold 0, Radius 1 px, Temporal Filtering off with Amount 100% and Motion Sensitivity 50%, Sample Selection Automatic, Number of Samples 8, Sample Size 24 px, Source Frame 0, Sample Box Color white, Noise Sample Points (0.5, 0.5), Viewing Mode Preview (documented default), Amount 0% (documented default), Blur Matte 0 px, Matching Color #808080 (documented neutral gray), Invert Match off (documented), Matching Tolerance 20%, Match Color Using RGB (documented default), Matching Softness 0%, Mask Layer None, If Mask Size Differs Stretch To Fit, Combine Match and Mask Using Screen, Preview Center (0.5, 0.5), Preview Width/Height 200 px (documented 200x200 preview), Show Box on, Preview Box Color white.

Approximations and caps:

- AE builds a grain model from many automatic/manual samples; NinoCut analyses at most **4 sample squares** (4 quads of 2x2 pixels each) to stay inside the fuel budget and uses only the luminance high-pass RMS. That estimate drives the auto-gain only; the spatial filters use a fixed edge-preserving range sigma of 0.07.
- The spatial denoiser is a deterministic 3x3 bilateral fine pass plus a stepped 3x3 coarse pass (effective 2..4 px reach), not AE's per-pixel statistical estimator; there is no wavelet/DCT block filtering. **Passes 3 and 4 are identical** (step capped at 3 px).
- Number of Samples is limited to 1..8; only min(N, 4) squares affect the estimate, all N (up to 8) are drawn in Noise Samples view.
- Noise Sample Points is a single vec2 anchor rather than an arbitrary list of per-point coordinates; the remaining points are generated by the documented R2 offset layout.
- **Source Frame** is accepted for parity but cannot sample any other frame: NinoCut effects receive only the supplied source image.
- **If Mask Size Differs** is accepted for parity; NinoCut cannot read extra-input dimensions, so the mask is always sampled 1:1 at frame pixel coordinates (Center and Stretch To Fit are identical when sizes match).
- **Preview** is a display mode; the full frame is still computed. Viewing modes are part of the rendered output (use Final Output for delivery renders).
- Temporal filtering blends the processed current pixel with raw previous/next pixels (cross-frame noise statistics are not modelled); missing or transparent neighbours are ignored.
- Unsharp Mask uses the fine/coarse denoise passes as its blur estimate; the radius maps onto 0..2 px effective blur scales and clamps beyond 2 px.
- Clean Solid Areas uses |source - denoised| detail magnitude as a low-variation proxy.
- Fuel: 4 passes total (3 rgba32f passes + shader), fixed 3x3 + 3x3 loops, up to 4 sample quads, optional 8 temporal reads and optional 5-tap matte blur. Typical cost is about 25 four-channel tap equivalents per pixel (bounded, resolution-independent loop counts); the 200M/frame fuel budget is comfortably met at test resolution and scales linearly with pixel count.

## Parameters

```
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| noise_reduction | float | 1 | 0..2 (x) | Overall spatial noise-reduction strength. 0 disables spatial denoising (use with Temporal Filtering for buzzing noise). Effective factor = clamp(noise_reduction * channel * auto_gain, 0, 1). |
| red_noise_reduction | float | 1 | 0..2 (x) | Red channel reduction multiplier. |
| green_noise_reduction | float | 1 | 0..2 (x) | Green channel reduction multiplier. |
| blue_noise_reduction | float | 1 | 0..2 (x) | Blue channel reduction multiplier. |
| passes | int | 2 | 1..4 | Maximum noise radius: coarse filter step clamp(round(passes),1,3) px; effective reach 2..4 px. Passes 3 and 4 are identical. |
| mode | enum | "Multichannel" | Multichannel, Single Channel | Multichannel: shared cross-channel weights and Chroma Suppression available. Single Channel: R, G, B, A filtered independently; Chroma Suppression ignored. |
| chroma_suppression | float | 0 | 0..100 (percent) | Multichannel only: scales chroma around Rec.709 luma by (1 - value/100); 100 = grayscale. |
| texture | float | 0 | 0..100 (percent) | Pass-through of low-level removed signal: RGB = mix(denoised, source, texture/100). 100 leaves RGB unchanged. |
| noise_size_bias | float | 0 | -100..100 (percent) | Filter-scale blend mix(fine, coarse, 0.5 + 0.5*bias/100). Negative removes small grains harder; positive removes larger noise harder. |
| clean_solid_areas | float | 0 | 0..100 (percent) | Extra blend toward coarse filter in low-variation areas (1 - smoothstep(0.015, 0.06, detail)). |
| unsharp_amount | float | 0 | 0..500 (percent) | Unsharp masking amount after denoising (0 = off). |
| unsharp_threshold | float | 0 | 0..255 (levels) | Luminance-difference threshold in 8-bit levels; gate = smoothstep(th, th + 1/255, abs(dl)). |
| unsharp_radius | float | 1 | 0.1..20 (px) | Blur scale: <1 mixes toward unsharpened, 1 = fine pass, >=2 = coarse pass (clamped beyond 2). |
| temporal_filtering | bool | false | bool | Enable blending with previous_frame / next_frame where available. |
| temporal_amount | float | 100 | 0..100 (percent) | Blend strength; each available neighbour contributes up to 0.5 * amount/100. |
| temporal_motion_sensitivity | float | 50 | 0..100 (percent) | Motion tolerance tau = 0.02 + 0.23*value/100; lower rejects motion earlier (less streaking). |
| sample_selection | enum | "Automatic" | Automatic, Manual | Automatic = R2 layout across the frame shifted by anchor - 0.5. Manual = sample 0 at anchor, others via R2 offsets. |
| number_of_samples | int | 8 | 1..8 | Sample squares 1..8; estimate uses first min(N,4); Noise Samples view draws up to 8. |
| sample_size | float | 24 | 4..64 (px) | Sample square side in px (24 px like AE sample squares); jitters the 2x2 analysis quad. |
| source_frame | int | 0 | 0..99999 | Accepted for AE parity; only the supplied source image can be sampled by NinoCut. |
| sample_box_color | color | "#ffffff" | color | Sample square outline/tint color in Noise Samples view. |
| noise_sample_points | vec2 | [0.5,0.5] | normalized vec2 | Normalized anchor for sample layout (Automatic shift / Manual anchor). |
| viewing_mode | enum | "Preview" | Final Output, Noise Samples, Preview, Blending Matte | Final Output, Preview (default; rectangle only), Blending Matte (grayscale), Noise Samples (diagnostic overlay). |
| amount | float | 0 | 0..100 (percent) | Blend with Original: 0% processed everywhere, 100% keeps white matte areas original; black matte areas are always processed. |
| blur_mat | float | 0 | 0..100 (px) | 5-tap cross blur radius of the matte in px. |
| matching_color | color | "#808080" | color | Color compared for the color-matching matte (neutral gray default). |
| invert_match | bool | false | bool | Inverts the color-matching matte (matching pixels become black/processed). |
| matching_tolerance | float | 20 | 0..100 (percent) | Similarity radius T = tolerance/100; d <= T matches. |
| match_color_using | enum | "RGB" | RGB, Hue, Chroma | Distance criterion: RGB (euclidean/sqrt(3)), Hue (hue angle, normalized), Chroma (max-min chroma difference). |
| matching_softness | float | 0 | 0..100 (percent) | Transition width S: matte = 1 - smoothstep(T, T+S, d). |
| mask_layer | enum | "None" | None, Mask Input | None or Mask Input (combines optional mask input, premultiplied luma). |
| mask_size_mode | enum | "Stretch To Fit" | Stretch To Fit, Center | Accepted for parity; mask is always sampled 1:1 at frame coordinates (both options equal for equal sizes). |
| combine_match_and_mask | enum | "Screen" | Screen, Multiply | Screen: white where either is white. Multiply: white where both are white. |
| preview_center | vec2 | [0.5,0.5] | normalized vec2 | Normalized center of Preview rectangle. |
| preview_width | float | 200 | 1..4096 (px) | Preview rectangle width px. |
| preview_height | float | 200 | 1..4096 (px) | Preview rectangle height px. |
| preview_show_box | bool | true | bool | Draw 1 px outline around the Preview rectangle. |
| preview_box_color | color | "#ffffff" | color | Preview box outline color. |
```

## Presets

| Preset | Description |
| --- | --- |
| `light` | Gentle cleanup with mild sharpening (Noise Reduction 0.6, Passes 1, Texture 10%, Unsharp 40%). |
| `standard` | Balanced denoise (Noise Reduction 1.0, Passes 2, Chroma Suppression 30%, Clean Solid Areas 20%, Unsharp 60%). |
| `heavy` | Strong denoise (Noise Reduction 1.6, all channels 1.2, Passes 3, Chroma 70%, Clean Solid 50%, Unsharp 80%). |
| `temporal_buzz` | Temporal-only averaging: Noise Reduction 0, Temporal Filtering on, Amount 100%, Motion Sensitivity 30%. |
| `single_channel_mono` | Single Channel mode, Noise Size Bias +20%, Clean Solid Areas 30%, light unsharp mask. |
| `color_match_keep_reds` | Color-matching matte around #d04030 (tolerance 25%, softness 20%), Amount 100%, Blur Matte 4 px, Chroma 40%. |
| `masked_review` | Mask Input combined with the color matte using Screen, Amount 100%, Blur Matte 2 px. |
| `samples_view` | Noise Samples view with yellow (#ffcc00) 24 px sample boxes, 6 samples. |

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\remove_grain' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\remove_grain' --json
```

License MIT. Original NinoCut DSL v3 implementation based on public After Effects documentation; no third-party source code or assets.
