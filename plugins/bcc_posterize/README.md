# BCC Posterize

NinoCut MainFX effect `com.themikudev.mainfx.bcc_posterize` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Posterize** (BCC Art Looks), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC Posterize is to reduce the image's color count by independently lowering the number of discrete levels in each color channel, with optional biased levels, softened transitions, blur before/after posterization and scrambled output levels.

### Clean-room model

1. **Input**: premultiplied RGBA `(r,g,b,a)` is un-premultiplied to straight RGB; output is re-premultiplied by the unchanged source alpha.
2. **Pre Blur** (default 0 = early-out): compact 2-tap horizontal average of straight RGB with the right neighbour `(x+1, y)` (nearest, clamped edges), blended by `pre_blur/100`.
3. **Levels**: `n = max(2, round(levels))` per channel. While **Lock Level Count** is on, Red Levels is the master for R, G and B (Green/Blue Levels are ignored); off uses each channel's own count.
4. **Quantization** per channel with `x = c*(n-1) + bias`, `bias = bias%/100` (one level step at +/-100):
   - `k = floor(x)`, `f = fract(x)`;
   - hard step `f >= 0.5 ? 1 : 0` when Soften is 0; for Soften `s > 0` the step becomes `smoothstep(0.5 - s/2, 0.5 + s/2, f)`, widening the transition around mid-level;
   - **Scramble**: the rounded level `k0 = clamp(floor(x + 0.5), 0, n-1)` seeds a deterministic signed hash `hash2(k0*1.371 + chan*17.13 + 0.5, seed*0.713 + chan*5.91 + 1.0)*2-1`; displacement `d = round(h * maxDist) * scramble/100` with `maxDist = maximum_scramble/100 * (n-1)` level steps and channel index 1/2/3;
   - result `clamp((k + step + d) / (n-1), 0, 1)`.
5. **Post Blur** (default 0 = early-out): quantizes the straight right neighbour `(x+1, y)` with the same settings and averages `0.5*(q + qRight)`, blended by `post_blur/100`.
6. **Mix with Original** `m = mix_with_original/100`: `out = mix(result, source, m)`; re-premultiplied by source alpha.

All undocumented formulas (bias unit, soften curve, scramble hash/seed use, blur kernel) are clean-room approximations. Shared Continuum controls (GPU Rendering, Mocha/PixelChooser, Compare Mode, Beat Reactor) are not implemented.

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| lock_level_count | bool | true | - | Links levels: Red Levels drives R, G and B. |
| red_levels | int | 8 | 2..64 | Distinct red levels (master when locked). |
| green_levels | int | 8 | 2..64 | Distinct green levels (unlocked). |
| blue_levels | int | 8 | 2..64 | Distinct blue levels (unlocked). |
| red_bias / green_bias / blue_bias | float | 0 | -100..100 % | Shifts thresholds by up to one level step. |
| red_soften / green_soften / blue_soften | float | 0 | 0..100 % | Widens the quantization step into a smoothstep transition. |
| pre_blur | float | 0 | 0..100 % | 2-tap horizontal blur before quantization. |
| post_blur | float | 0 | 0..100 % | 2-tap horizontal blur with the quantized right neighbour. |
| red_scramble / green_scramble / blue_scramble | float | 0 | 0..100 % | Deterministic level scramble weight per channel. |
| maximum_scramble | float | 50 | 0..100 % | Max scramble distance as % of (N-1) level steps. |
| random_seed | int | 1 | 0..9999 | Scramble hash seed. |
| mix_with_original | float | 0 | 0..100 % | 0 = posterized result, 100 = source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| classic_8 | Default eight levels per channel. | locked, 8 levels |
| rgb_levels | Independent warm selective counts. | unlocked, R6/G8/B4 |
| bold_three | Hard graphic poster. | locked, 3 levels |
| soft_pastel | Soft transitions and light post blur. | 6 levels, soften 45, bias 12, post_blur 15 |
| blurred_ten | Pre-blurred ten-level poster. | 10 levels, pre_blur 30 |
| scrambled_8 | Scrambled level indices. | 8 levels, scramble 100, max 40, seed 7 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call fuel budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. The default and all zero-blur configurations are closed-form per-pixel math with **zero texture taps**, zero loops and a handful of deterministic hash calls, so fuel use is small and resolution-independent. Pre/Post Blur are early-outed when 0; when active each adds one nearest RGB neighbour tap (4 scalar fetches) so fuel stays modest. Only the clean-room `hash2`-based scramble and quantization are evaluated (no buffers, no extra passes, no extra inputs). Build validation with SDK 1.8.0 `Build.exe --check` / build passes; render validation is performed by the suite harness.
