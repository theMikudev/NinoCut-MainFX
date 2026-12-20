# Posterize

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_posterize` (catalog `fx-sapphire-posterize`, vendor Boris FX Sapphire 2027, category AutoPaint & HalfTone, plug-in id S_Posterize, Stylize submenu). Built from the public Boris FX documentation summary, documented inputs and documented control table; internal formulas are clean-room definitions below.

## Behaviour

Posterize reduces the number of colors in the source, replacing texture and noise with solid color regions.

### 1. Smooth Source (`po_smooth_h`, `po_smooth_v`)

Optional pre-blur before posterizing: Gaussian sigma `s = SmoothSource * 0.5 * min(width, height)` pixels, implemented as a fixed normalised 5-tap separable Gaussian at offsets `k*s` (k = -2..2, weights `exp(-0.5*k^2)`, bilinear clamp). Below `s = 0.001` the source is copied unchanged. SmoothSource is the only input to these passes (optional mask blur is separate).

### 2. Posterization (final shader)

- **Opacity** modes: `Normal` unpremultiplies the smoothed source by alpha; `All Opaque` treats stored RGB as opaque; `As Premult` uses stored premultiplied RGB as the working color. Output alpha is 1 in All Opaque, otherwise the source alpha.
- **Amount** sets the quantization level count `N = max(2, round(mix(32, 2, Amount)))` (Amount 0 -> 32 levels, 0.1 -> 29, 0.5 -> 17, 1 -> 2). `M = N - 1`.
- **Soft quantizer**: for channel value `v` (0..1) and phase `p` (level units): `x = clamp(v,0,1) * M + p`, `k = floor(x)`, `f = x - k`;
  `s = step(0.5, f)` when Smooth Edges < 0.0001, else `s = smoothstep(0.5 - 0.5*SmoothEdges, 0.5 + 0.5*SmoothEdges, f)`; quantized value `q = clamp((k + s) / M, 0, 1)`. Then `q = mix(q, v, SmoothEdges)`: Smooth Edges widens the region-edge transition and at 1 returns the unquantized value, so no posterize effect remains.
- **RGB posterize** (Preserve Chroma = 0): each channel quantized with phase `ColorPhase + PhaseRed/Green/Blue`.
- **Luma-only posterize** (Preserve Chroma = 1): `Y = Rec.709 luma` of the working RGB, quantized with `ColorPhase` to `Yq`; chroma is left unchanged additively: `out_c = clamp(rgb_c + (Yq - Y), 0, 1)`. Phase Red/Green/Blue have no effect in this mode.
- **Preserve Chroma** interpolates linearly between the RGB result (0) and the luma-only result (1).
- **Grade**: `Scale Lights` multiplies RGB; `Offset Darks` adds `OffsetDarks * (1 - clamp(luma, 0, 1))` gray to RGB; `Saturation` scales chroma around Rec.709 luma (-2..8, 0 = monochrome). Result clamped to 0..1.
- **Mask** (optional `mask` input, active only when `use_mask` is on and the input is present): matte from **Mask Use** (Luma = Rec.709 of straight mask RGB; Alpha = mask alpha), blurred by **Blur Mask** (Gaussian sigma in pixels, fixed normalised 5-tap separable kernel at offsets k*sigma, weights exp(-0.5*k²)), optionally inverted, then `mix(Source, Result, M)` (white = posterized result, black = source). Output RGB is premultiplied by output alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 0.1 | 0..1 | Increase for fewer and larger regions of solid color, decrease for more colors and more steps. Clean-room mapping: quantization levels N = max(2, round(mix(32, 2, Amount))) (Amount 0 -> 32 levels, 0.1 -> 29, 0.5 -> 17, 1 -> 2). Default 0.1. |
| preserve_chroma | float | 1 | 0..1 | 1 posterizes only Rec.709 luma and leaves chroma unchanged (additive rgb - luma kept); 0 posterizes RGB channels independently (luma and chroma), which shows more color fringes between regions; intermediate values interpolate. Default 1. |
| smooth_edges | float | 0.1 | 0..1 | Softens the transitions between color regions to reduce aliasing. Clean-room: widens the quantizer step into a smoothstep of width Smooth Edges and blends toward the unquantized value; at 1 the result equals the (smoothed) source and no posterize effect remains. Default 0.1. |
| smooth_source | float | 0.008 | 0..100 | Blurs the input clip before posterizing to reduce noise and jagged edges. Clean-room: Gaussian sigma = Smooth Source * 0.5 * min(width, height) pixels, fixed normalised 5-tap separable kernel. Default 0.008; documented range 0 or greater, capped at 100. |
| color_phase | float | 0 | -8..8 | Shifts color boundaries in level units (1 = one quantisation step, a phase of 1 is equivalent to 0). Also shifts the luma boundaries in Preserve Chroma mode. Default 0; documented range any, capped at -8..8. |
| phase_red | float | 0 | -8..8 | Additional phase shift for the red channel boundaries when not preserving chroma. No effect when Preserve Chroma is 1. Default 0; clean-room cap -8..8. |
| phase_green | float | 0 | -8..8 | Additional phase shift for the green channel boundaries when not preserving chroma. No effect when Preserve Chroma is 1. Default 0; clean-room cap -8..8. |
| phase_blue | float | 0 | -8..8 | Additional phase shift for the blue channel boundaries when not preserving chroma. No effect when Preserve Chroma is 1. Default 0; clean-room cap -8..8. |
| scale_lights | float | 1 | 0..8 | Scales the result; increase for a brighter result. Default 1. |
| offset_darks | float | 0 | -8..2 | Adds this gray value to the darker regions of the result, weighted by (1 - luma); negative values increase contrast. Default 0, range -8..2. |
| saturation | float | 1 | -2..8 | Scales color saturation around Rec.709 luma; 0 gives monochrome, negative values invert chroma. Default 1, range -2..8. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | How input opacity is processed: All Opaque treats the source as opaque (alpha 1, output alpha 1); Normal processes alpha normally; As Premult uses stored premultiplied RGB. Default Normal. |
| use_mask | bool | false | bool | NinoCut integration toggle: blend the result with the source through the optional mask input (white = posterized result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| mask_use | enum | "Luma" | Luma, Alpha | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| blur_mask | float | 0.05 | 0..100 | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalised 5-tap separable approximation). Default 0.05; capped at 100. |
| invert_mask | bool | false | bool | Invert the matte after blurring so posterizing applies where the mask is black instead of white. Default off. |

Animatable: all float parameters except the enum/bool toggles.

## Inputs

- **mask** (optional, `--effect-input mask=<png>`): result/source blend matte, active only when `use_mask` is on.

## Presets

- `classic_posterize`: Documented Sapphire defaults: Amount 0.1, Preserve Chroma 1, Smooth Edges 0.1, Smooth Source 0.008, Color Phase 0.
- `comic_poster`: Bold posterized comic-book bands with punchy saturation.
- `rgb_poster`: Independent RGB channel posterization with staggered phases for color fringes.
- `eighties_pop`: Bright neon pop-art color blocks with pre-blurred source and boosted saturation.
- `soft_steps`: Gentle posterization with wide smoothed region edges and slight dark lift.
- `mono_poster`: High-contrast monochrome posterized bands.
- `masked_poster`: Posterizes through the optional mask input (supply --effect-input mask=...).

`masked_poster` expects `--effect-input mask=<png>`.

## Cost, fuel and limits

- 5 rgba32f passes + final shader (6 of max 8): Smooth Source blur = 5 taps x 4 channels horizontal + 5 taps x 4 channels vertical (20 channel samples each; skipped when sigma < 0.001); mask prep + 5-tap separable scalar mask blur (always executed, at most 10 scalar taps). Final shader is closed-form (no loops).
- **Verified fuel limits (NinoCut 1.8.0: 200M + 1024 fuel/pixel)**: all 8 renders (default + 7 presets) pass at 64x64 (fuel budget 204,194,304); default additionally verified at 80x80 (budget 206,553,600) and 96x54, and measured fuel exhaustion at 128x72 (budget 209,437,184) because the 5-tap Smooth Source and mask blur passes execute their bilinear taps per pixel.
- Clean-room approximations: the Amount -> level count mapping, soft-step quantizer, additive chroma preservation, Smooth Source blur sigma/kernel, offset-darks weighting and mask-blur kernel are explicit clean-room definitions, not Boris FX internals. Mocha/tracking, preset browser and host UI are not implemented. Output is RGBA8 premultiplied at source dimensions.
