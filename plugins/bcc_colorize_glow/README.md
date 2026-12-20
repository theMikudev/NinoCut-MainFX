# BCC Colorize Glow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_colorize_glow` (category BCC Stylize, clean-room remake). Clean-room remake of the documented Boris FX Continuum 2027 **BCC Colorize Glow** filter (BCC Stylize category). Built only from the public control list in `research/parts/third_continuum.md`; no vendor source code was used. The public documentation does not publish defaults, ranges or internal formulas, so every concrete range, default and formula below is an explicit clean-room definition.

## Function

BCC Colorize Glow derives a glow from one chosen channel (or an edge mode), blurs it, colors it with a gradient ramp and either composites it with the source or displays glow-only views.

## Behavior and formulas (explicit NinoCut definition)

- **Glow Channel (`glow_prep` pass):** source values are read from the current pixel (premultiplied RGB and alpha): Luma = `0.2126 r + 0.7152 g + 0.0722 b`; Red/Green/Blue = that premultiplied channel; Luma Inverse = `1 - Luma`; Unmultiplied Luma = Rec.709 luma of un-premultiplied straight RGB; Alpha = source alpha. **Luma Edges** takes a 2-point horizontal difference of premultiplied luma at `x +/- (1 + Smooth Details)` px (6 source fetches, 2 positions); **Alpha Edges** uses the same 2-point difference on alpha (2 fetches). Edge modes multiply the absolute difference by Edge Intensity/100 and clamp to 0..1. The result is thresholded: `v = clamp((raw - Threshold/100) / (1 - Threshold/100), 0, 1)`.
- **Blur (`glow_h`, `glow_v` passes):** effective radius `R = (Blur Amount * 0.5 + Edge Bloom * 0.25 + Softness * 0.25) * (0.5 + Spread/100)` px. Each pass is a 3-tap kernel `[0.25, 0.5, 0.25]` with bilinear pass taps at `+/-R`; when `R < 0.5` the pass early-outs to a single center tap. Spread 50 = 1x reach, 0 = 0.5x, 100 = 1.5x. Softness and Edge Bloom are folded into the radius (clean-room approximation; no extra blur pass).
- **Overdrive / Glow Offset:** `os = Overdrive Soften/100 * 0.5`; `g1 = clamp((g - os) / max(1 - os, 0.05), 0, 1)`; `g2 = clamp(g1 * (1 + Overdrive Amount/100), 0, 1)`; `shaped = clamp(g2 + Glow Offset/100, 0, 1)`. Glow Map displays `shaped` as grayscale.
- **Color ramp:** when Color Preset is Custom, `shaped` indexes the typed 2..8-stop `glow_gradient` at position `shaped` (0 = weak glow, 1 = brightest); stop alpha scales glow amount. Otherwise a built-in clean-room 4-stop piecewise-linear ramp is used: Rainbow, Heat, Ice, Neon or Gold.
- **Colorized glow and alpha:** `drive = shaped * Intensity/100 * Glow Opacity/100`; colored glow RGB = `clamp(ramp_rgb * drive * rampAlpha, 0, 1)`. If Opaque Glow is off, glow alpha = `max(gcol_r, gcol_g, gcol_b)` (dark ramp ends are more transparent); if on, glow alpha = `clamp(drive * rampAlpha, 0, 1)`. With Avoid Clipping off, glow alpha is multiplied by `step(0.0001, source alpha)` so it is confined to the source alpha footprint; with it on (default) the glow may spread across transparent pixels anywhere inside the same-size frame.
- **Output modes:** **Colorize** = premultiplied glow over source, alpha `sa + ga(1 - sa)`. For non-Normal Apply Modes, straight source and straight glow color are blended per channel (Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference), premultiplied by the output alpha and mixed with the Normal result by Apply Mix/100. **Glow Map** = grayscale shaped glow, alpha 1. **Matte with Glow** = colorized glow alone as premultiplied RGB with alpha = glow alpha (transparent outside glow). **Mask Outside Glow** = source where glow alpha is >= ~0.02..0.20, else ruby #c81e3a, source alpha preserved. **View Source** = grayscale of the thresholded glow source before blur, alpha 1.
- **Mix with Original:** premultiplied `out = mix(filtered, source, Mix with Original/100)`; 0 = full effect, 100 = original.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `avoid_clipping` | bool | true | on / off | Effect Controls | Let glow spread across transparent pixels in-frame (on) or confine it to source alpha (off). |
| `glow_channel` | enum | "Luma" | Luma, Red, Green, Blue, Luma Inverse, Unmultiplied Luma, Alpha, Luma Edges, Alpha Edges | Effect Controls | Channel used to derive the glow. |
| `edge_intensity` | float | 100 | 0..200 % | Source Edges Group | Edge-difference gain for edge channels. |
| `smooth_details` | float | 0 | 0..16 px | Source Edges Group | Edge stencil spacing = 1 + Smooth Details. |
| `edge_bloom` | float | 0 | 0..64 px | Source Edges Group | Adds Edge Bloom * 0.25 px to the glow radius. |
| `blur_amount` | float | 18 | 0..64 px | Source Edges Group | Base blur diameter (radius contribution = 0.5 * Blur Amount). |
| `spread` | float | 50 | 0..100 % | Source Edges Group | Radius multiplier 0.5 + Spread/100. |
| `threshold` | float | 30 | 0..95 % | Source Edges Group | Source cutoff before normalization. |
| `overdrive_amount` | float | 0 | 0..200 % | Source Edges Group | Multiplies glow by 1 + Amount/100 after blur. |
| `overdrive_soften` | float | 0 | 0..100 % | Source Edges Group | Subtracts 0.5*Soften/100 from glow and renormalizes first. |
| `softness` | float | 0 | 0..64 px | Source Edges Group | Adds Softness * 0.25 px to the glow radius. |
| `intensity` | float | 100 | 0..500 % | Source Edges Group | Overall glow intensity. |
| `glow_offset` | float | 0 | -100..100 % | Source Edges Group | Bias added to the glow value after overdrive. |
| `color_preset` | enum | "Custom" | Custom, Rainbow, Heat, Ice, Neon, Gold | Source Edges Group | Ramp choice; Custom uses Glow Gradient. |
| `glow_gradient` | gradient | 5-stop violet-pink-orange-gold | 2..8 stops, positions 0..1 | Source Edges Group | Typed color ramp used when Custom. |
| `output` | enum | "Colorize" | Colorize, Glow Map, Matte with Glow, Mask Outside Glow, View Source | Composite Group | Output view mode. |
| `opaque_glow` | bool | false | on / off | Composite Group | Use coverage alpha instead of brightness-derived alpha. |
| `glow_opacity` | float | 100 | 0..100 % | Composite Group | Glow layer opacity. |
| `apply_mode` | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference | Composite Group | Glow-to-source blend mode in Colorize. |
| `apply_mix` | float | 100 | 0..100 % | Composite Group | Blend between Normal and Apply Mode RGB. |
| `mix_with_original` | float | 0 | 0..100 % | Composite Group | 0 = effect, 100 = original source. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_colorize` | Luma glow with default custom ramp, 18 px blur, 85% opacity. |
| `neon_edges` | Luma-edge glow, Neon ramp, overdrive and Screen blend. |
| `heat_halo` | Wide Alpha heat halo screened over source. |
| `glow_map_ice` | Grayscale alpha-derived glow map. |
| `glow_only` | Rainbow glow alone via Matte with Glow and Opaque Glow. |
| `mask_outside` | Source with ruby mask outside the Luma glow. |
| `soft_pastel` | Unmultiplied-luma Gold glow blended in Soft Light with 15% original mix. |

## Clean-room defaults, limits and approximations

- **Defaults** (undocumented officially, chosen here): Avoid Clipping on, Glow Channel Luma, Edge Intensity 100%, Smooth Details 0 px, Edge Bloom 0 px, Blur Amount 18 px, Spread 50%, Threshold 30%, Overdrive 0/0, Softness 0 px, Intensity 100%, Glow Offset 0%, Color Preset Custom, gradient violet -> magenta -> orange -> pale gold, Output Colorize, Opaque Glow off, Glow Opacity 100%, Apply Mode Normal, Apply Mix 100%, Mix with Original 0%.
- **Ranges** (undocumented officially, chosen here): edge_intensity 0..200%, smooth_details 0..16 px, edge_bloom 0..64 px, blur_amount 0..64 px, spread 0..100%, threshold 0..95%, overdrive_amount 0..200%, overdrive_soften 0..100%, softness 0..64 px, intensity 0..500%, glow_offset -100..100%, glow_opacity 0..100%, apply_mix 0..100%, mix_with_original 0..100%.
- **Approximations:** the "up to six colors" Color Preset ramps are built-in 4-stop piecewise-linear ramps; users wanting an exact six-color ramp can select Custom and supply six stops in `glow_gradient`. Softness and Edge Bloom are folded into the blur radius instead of separate blur passes. Edge modes use one 2-point horizontal difference instead of a 2D edge detector; Cartoon Edge modes and Cartoon Threshold are omitted. "Mask Outside Glow" uses the colorized glow alpha as the affected mask and ruby #c81e3a as the clean-room mask color. "Matte with Glow" outputs the glow alone with glow alpha (transparent areas show the host checkerboard). "View Source" shows the thresholded, pre-blur glow source. Avoid Clipping is emulated by masking to source alpha when off; same-size output cannot grow bounds. **Apply Mode** options are not enumerated in the public table and follow sibling BCC/MainFX conventions.
- **Not implemented:** Pixel Chooser / Mocha masks, Blur Quality menu, Cartoon Edge modes + Cartoon Threshold, Reduce Flicker (1-2-1/2-3-2/1-1-1), Compare Mode, Beat Reactor, GPU Rendering selector, Continuum factory presets. **Fidelity:** clean-room approximation; not pixel-identical to Boris FX Continuum.
- **Performance / fuel:** three passes + shader. `glow_prep` uses the current source pixel for non-edge channels; Luma Edges adds 6 source fetches (2 positions x RGB) and Alpha Edges adds 2 alpha fetches. Each blur pass uses a 3-tap kernel (center + 2 neighbors) with bilinear pass taps; radius < 0.5 px early-outs to one center tap. Shader reads `glow_v` (1 pass tap) plus `glow_prep` only in View Source. No loops. Host budget: `min(2,000,000,000, 200,000,000 + width * height * 1024)`; no CLI renders were run in this wave, so verify fuel at your target frame size.
- **State / determinism:** no temporal state, no noise; deterministic RGBA8 at source dimensions, 32-bit float math.
