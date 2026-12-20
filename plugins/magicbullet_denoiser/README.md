# Magic Bullet Denoiser III

NinoCut MainFX clean-room effect `com.themikudev.mainfx.magicbullet_denoiser` (catalog slug `magicbullet_denoiser`, type effect).

## Clean-room note

Magic Bullet Denoiser III is a Maxon (Red Giant) noise-reduction plug-in. Public documentation lists only five controls and their qualitative roles (Reduce Noise master control, Smooth Colors for color noise, Preserve Details after denoise, Sharpen Amount and Radius). No noise model, temporal/optical-flow logic, ML weights, defaults, ranges or formulas are published. This NinoCut plugin is a clean-room spatial approximation built from compact 5-tap kernels; temporal and machine-learning denoising cannot be replicated in a single-frame clean-room shader and are intentionally not claimed.

## Behavior and formulas

**Passes**: `dn_bilateral` (rgba32f) samples straight source RGB at the center, left, right, up and down neighbors (1 px). Weights: center 1.0, neighbor `0.25*exp(-0.5*((L_n-L_c)/sig)^2)` with `sig = 0.03 + 0.20*(reduce_noise/100)`; weighted average output. `dn_wide` (rgba32f) applies a 5-tap cross with weights center 0.4 and four bilinear neighbors 0.15 at radius `rad = 1 + floor(2*reduce_noise/100)` px (1 below 50, 2 at 50 and above) over `dn_bilateral`.

**Final shader** (straight RGB, premultiplied again by untouched alpha):
1. **Reduce Noise** (`rn = reduce_noise/100`): `base = mix(bilateral, wide, clamp(0.10 + 0.55*rn, 0, 0.70))`.
2. **Smooth Colors** (`sc = smooth_colors/100`): `Lm = luma(base)`, `Lw = luma(wide)`; each channel `f = Lm + mix(base-Lm, wide-Lw, 0.90*sc) * (1 - 0.15*sc)`; this blends chroma toward the wider pass and trims residual chroma.
3. **Preserve Details** (`pd = preserve_details/100`): `f += 0.75*pd*(source - bilateral)` (high-pass detail lost in the bilateral stage is added back).
4. **Sharpen** (`sh = sharpen_amount/100`, radius `rd = round(clamp(sharpen_radius,1,8))` px): unpremultiplied 4-neighbor average `avg` at offsets (+-rd,0),(0,+-rd); `f += 1.6*sh*(source - avg)`.
5. Clamp 0..1 and premultiply by source alpha.

**Early-outs**: fully transparent pixels or `reduce_noise = smooth_colors = sharpen_amount = 0` return the source unchanged (the two passes still execute because NinoCut runs named passes before the final shader).

**Presets**: light (30/20/55/10/1), standard (60/40/40/15/1), heavy (85/65/30/20/1), maximum (100/90/20/25/2), clean_cgi (40/85/50/8/1), sharpen_strong (65/40/35/75/2), neutral_bypass (0/0/100/0/1), in the order reduce_noise / smooth_colors / preserve_details / sharpen_amount / sharpen_radius.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `reduce_noise` | float | 60 | 0..100 | Denoise | Master control for how much spatial noise is removed: drives the bilateral range sigma (0.03 + 0.20*value/100) and the blend from the 5-tap bilateral base toward the wider 5-tap pass (0.10 + 0.55*value/100). 0 disables the noise-reduction stage. |
| `smooth_colors` | float | 40 | 0..100 | Denoise | Targets color noise: blends pixel chroma toward the wide-pass chroma by 0.90*value/100 and trims residual chroma by up to 15%. Works even when Reduce Noise is 0. |
| `preserve_details` | float | 40 | 0..100 | Denoise | Operates after noise reduction to bring back detail that may have been lost: adds 0.75*value/100 of the source-minus-bilateral high-pass detail back to the denoised image. |
| `sharpen_amount` | float | 15 | 0..100 | Sharpen | Post-denoise unsharp mask amount: adds (source - 4-neighbor average) * 1.6*amount/100 at the chosen radius. 0 disables sharpening. |
| `sharpen_radius` | float | 1 | 1..8 | Sharpen | Distance in whole pixels (rounded 1..8) of the 4 neighbor taps used to estimate the unsharp mask blur for edges and detail. |

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `light` | Mild noise cleanup for clean footage with detail preservation and gentle sharpening. | `{"reduce_noise":30,"smooth_colors":20,"preserve_details":55,"sharpen_amount":10,"sharpen_radius":1}` |
| `standard` | Default balanced denoise: moderate noise reduction, chroma smoothing, detail restore and light sharpen. | `{"reduce_noise":60,"smooth_colors":40,"preserve_details":40,"sharpen_amount":15,"sharpen_radius":1}` |
| `heavy` | Strong luminance and chroma noise reduction for high-ISO footage with tighter detail restore. | `{"reduce_noise":85,"smooth_colors":65,"preserve_details":30,"sharpen_amount":20,"sharpen_radius":1}` |
| `maximum` | Maximum smoothing for very noisy footage; wider 2 px sharpen radius recovers edge crispness. | `{"reduce_noise":100,"smooth_colors":90,"preserve_details":20,"sharpen_amount":25,"sharpen_radius":2}` |
| `clean_cgi` | Chroma-focused cleanup for CGI or motion graphics with strong color smoothing and mild luminance reduction. | `{"reduce_noise":40,"smooth_colors":85,"preserve_details":50,"sharpen_amount":8,"sharpen_radius":1}` |
| `sharpen_strong` | Denoise followed by an aggressive 2 px unsharp mask for soft or slightly defocused sources. | `{"reduce_noise":65,"smooth_colors":40,"preserve_details":35,"sharpen_amount":75,"sharpen_radius":2}` |
| `neutral_bypass` | Pass-through: Reduce Noise 0, Smooth Colors 0 and Sharpen 0 leave the source untouched. | `{"reduce_noise":0,"smooth_colors":0,"preserve_details":100,"sharpen_amount":0,"sharpen_radius":1}` |

## Limitations, approximations and fuel

- **Spatial only**: Magic Bullet Denoiser III's vendor temporal coherence, motion estimation and learned noise modeling are not reproduced. Because every frame is filtered independently, heavy settings can produce temporal shimmer on fast-moving footage; prefer `light` or `standard` for motion, and `heavy`/`maximum` for static or slow shots or pre-keyed plates.
- **Kernel caps**: 5-tap cross kernels only (radius 1 bilateral, radius 1-2 wide cross; sharpen uses 4 neighbors at 1..8 px). Large blur-like noise clumps are only partially removed; chroma smoothing is the main tool for color blotches.
- **Fuel**: two rgba32f passes (5 source taps + 5 pass taps / 4-channel work) plus a final shader with up to 4 extra 4-channel neighbor taps for sharpening. No loops or extra inputs; designed to stay well within the default 1024 fuel-per-pixel budget. The passes execute even when the shader early-outs.
