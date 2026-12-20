# BCC Median

NinoCut MainFX effect `com.themikudev.mainfx.bcc_median` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Median** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. (The separate `median` plugin in this suite mirrors After Effects Median; this plugin implements the Continuum BCC Median controls.)

## Behavior

The documented purpose of BCC Median is to make each pixel resemble the majority of its neighbors, producing a smeary painterly appearance while keeping sharp edges at neighborhood boundaries and removing salt-and-pepper spikes.

### Clean-room model

1. **Input**: premultiplied RGBA is un-premultiplied to straight RGB (0 when alpha <= 0.00001). Early-out: Median Level 0 or Compositing None leaves the source unchanged.
2. **Tap grid (bounded to 9 taps / 3x3)**: `du = median_length/2`, `dv = median_width/2`, angle `a = median_angle`; the 9 taps are at offsets `(iu*du*cos a - iv*dv*sin a, iu*du*sin a + iv*dv*cos a)` for `iu, iv in {-1, 0, 1}` (so total extent = Length along rotated X and Width along rotated Y; the centre tap is the pixel itself). With **Enable Fractional** off, offsets are rounded to whole pixels and sampled nearest; with it on, fractional offsets are sampled bilinearly for smooth animation. Taps clamp to frame edges.
3. **Channel key** (`channel`): Luminance = 0.2126R+0.7152G+0.0722B; Lightness = (max+min)/2; Brightness = max(R,G,B); Hue = HSV hue / 360; Saturation = HSV saturation; Alpha; Red; Green; Blue (all keys 0..1).
4. **Softened order statistic**: the 9 values are sorted ascending (exact 28-comparator Batcher odd-even mergesort network per array; verified on all 512 0-1 inputs). Hard median = 5th value (index 4). With **Softness** `s = softness/100`: `soft = mix(sorted[4], 0.5*(sorted[3] + sorted[5]), s)`, blending the 5th order statistic toward the mean of the 4th and 6th order statistics (indices 3 and 5 of 0..8).
5. **Modes**:
   - **Pixel Selected by Channel**: the tap whose channel key is closest to the soft median key is copied as a whole (straight RGB + its alpha). Ties keep the lower tap index.
   - **Selected Channel Only**: only the selected channel is replaced by its own soft median (Red/Green/Blue update that RGB channel; Alpha updates alpha); other channels stay at the centre pixel.
   - **RGBA Separately**: independent soft median of R, G, B and (when alpha is used) A.
   - **Most Common Pixel**: each tap's RGB is quantised into 4x4x4 bins (`16*floor(R*4) + 4*floor(G*4) + floor(B*4)`, clamped); the tap with the most taps in its bin wins; ties are broken by proximity of the channel key to the soft median key.
6. **Median Level** `w = median_level/100` scales the blend; **Compositing**:
   - **Over**: `out_straight = mix(source_straight, median, w)`; alpha = source alpha if Preserve Alpha, else `mix(source_alpha, median_alpha, w)`.
   - **Apply Modes**: same as Over with `w' = w * clamp(0.25 + |key_center - soft_median_key|, 0, 1)` (full strength on outlier pixels, 25% on flat areas) - clean-room approximation of apply-mode blending.
   - **Under**: median layer sits beneath the source: `lay = w * (preserve_alpha ? source_alpha : median_alpha)`; premultiplied `out = source_premul + median*lay*(1 - source_alpha)`, `out_alpha = source_alpha + lay*(1 - source_alpha)`; opaque source pixels therefore cover the median layer and it shows only through transparency.
   - **None**: identity.
7. **Output**: premultiplied RGBA8, then **Mix with Original** `k`: premultiplied RGBA = `mix(result, source, k)`.

All numeric curves and selection rules are clean-room approximations; Continuum does not document defaults, ranges, formulas or tap counts. The 3x3 grid is a NinoCut fuel bound (max 9 taps instead of a full Length x Width kernel). GPU Rendering, Mocha/PixelChooser and Compare Mode are shared controls and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "Pixel Selected by Channel" | Pixel Selected by Channel, Selected Channel Only, RGBA Separately, Most Common Pixel | Median selection rule. |
| channel | enum | "Luminance" | Luminance, Lightness, Brightness, Hue, Saturation, Alpha, Red, Green, Blue | Channel key. |
| preserve_alpha | bool | true | - | Keep source alpha; off lets alpha follow the median. |
| median_length / median_width | float | 9 / 9 | 1..64 px | Total extents of the 9-tap grid along rotated X / Y. |
| median_angle | float | 0 | -180..180 deg | Grid rotation. |
| enable_fractional | bool | false | - | Bilinear fractional taps (on) vs rounded nearest taps (off). |
| median_level | float | 100 | 0..100 % | Blend amount; 0 = identity. |
| softness | float | 0 | 0..100 % | Blends the 5th sorted value toward the mean of the 4th and 6th sorted values (indices 3 and 5). |
| compositing | enum | "Over" | None, Under, Over, Apply Modes | How the median result combines with the source. |
| mix_with_original | float | 0 | 0..100 % | 0 = median result, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| default_painterly | Default Luminance-guided selection, 9x9 grid, softened keys. | mode Pixel Selected by Channel, softness 15 |
| salt_pepper_rgba | Exact per-channel RGBA median for noise spikes. | RGBA Separately, 5x5, softness 0 |
| directional_brush | Long Luminance-only stroke at 35 degrees. | Selected Channel Only, 33x3, angle 35, fractional, softness 25 |
| poster_blocks | Most-common quantised color on a wide 15x15 grid. | Most Common Pixel, 15x15 |
| hue_brush | Hue-only median along a long fractional stroke. | Selected Channel Only, Hue, 21x5, angle 60, fractional |
| soft_matte_under | Alpha-guided selection composited under the source. | Alpha, preserve_alpha false, 13x13, Under, mix 20 |
| fine_denoise | Gentle compact RGBA-separate median at 80% level. | RGBA Separately, 3x3, softness 10, level 80 |
| apply_outliers | Outlier-weighted Apply Modes compositing. | Pixel Selected by Channel, 11x11, Apply Modes, softness 20 |

## Fuel budget and verified limits

SDK 1.8.0 budget: `min(2,000,000,000, 200,000,000 + width*height*1024)`. Constant per-pixel work: exactly 9 bilinear (Enable Fractional on) or nearest taps x 4 scalar fetches; 4 or 5 fixed 28-comparator sorting networks (9 keys, one or three channels, optional alpha); no loops over parameters, no buffers, no extra inputs, no extra passes. Early-outs: Median Level 0 and Compositing None. Build validation with SDK 1.8.0 `Build.exe --check` and build pass; render validation is performed by the suite harness.