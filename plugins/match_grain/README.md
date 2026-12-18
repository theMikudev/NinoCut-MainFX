# Match Grain

NinoCut MainFX effect `com.themikudev.mainfx.match_grain`, ported from After Effects 27.0.1 Noise & Grain -> Match Grain (catalog `fx-native-match-grain`). Output is `rgba8`, same dimensions, premultiplied RGBA (source alpha is preserved).

Match Grain matches noise between two images by sampling grain from a **Noise Source layer** (required extra input `noise_source`) and synthesizing matching grain on the destination layer (the plugin source). It only adds noise; it cannot remove grain from the destination. NinoCut samples a single `sample_size x sample_size` patch (default 24x24 px, matching AE's 24x24 px grain sample squares) from the noise source and synthesizes new grain from the measured statistics. Adobe does not publish the sampling/analysis algorithm or numeric defaults; the model below is the explicit NinoCut definition and approximation.

## Noise Source sampling (explicit NinoCut model)

- **Input assumption:** NinoCut cannot read extra-input dimensions or resample a second layer. `noise_source` is sampled 1:1 in its native pixel coordinates and treated as sharing the destination layer's dimensions (`width`, `height`). Pre-size the noise source to the layer (64x64 noise source for a 64x64 layer) and keep it opaque.
- **Patch center:** `(cx, cy) = sample_position * (width, height)`; patch side `S = clamp(round(sample_size), 8, 64)` px.
- **8 fixed analysis quads:** iteration `i = 0..7` places quads on a 4x2 grid across the patch: `tx = (mod(i,4)+0.5)/4`, `ty = (floor(i/4)+0.5)/2`, top-left pixel `(floor(cx + (tx-0.5)*S), floor(cy + (ty-0.5)*S))` clamped to the layer minus 1 px. Each quad reads the 2x2 nearest-filtered pixels of `noise_source` for R, G and B.
- **High-pass statistics:** per channel `h = (v00 + v11 - v10 - v01) * 0.25` (the checkerboard high-pass that cancels local brightness and isolates pixel-scale grain); `rms_c = sqrt(mean(h^2))` over the 8 quads. Luminance RMS combines Rec.709 variances: `var_l = (0.2126*rms_r^2 + 0.7152*rms_g^2 + 0.0722*rms_b^2)`, `rms_l = sqrt(var_l)`.
- **Compensate for Existing Noise (0..100%):** the destination source layer is measured with the same 8-quad high-pass over a fixed 4x2 grid spanning the whole frame; `var_d` is its Rec.709 variance. Effective scale `s = sqrt(max(rms_l^2 - comp*var_d, 0)) / rms_l`; all sampled channel RMS values are multiplied by `s`, so at 100% only the variance difference toward the noise source is added.
- **Sampled synthesis parameters:** per-channel weights `w_c = clamp(rms_c_eff / max(rms_l_eff, 0.0001), 0, 3)`; base amount `A = clamp(5.5 * rms_l_eff, 0, 1) * intensity` (derived from `rms_l_eff`, the luminance RMS after compensation). Because the 8 quad positions depend only on parameters, every pixel derives the same statistics, giving spatially uniform grain.
- **Approximation vs After Effects:** AE automatically selects and analyzes many sample squares, extracts a full grain model (including grain size, color correlation and tonal variation) and applies it with preview compensation. NinoCut uses 8 fixed quads over one user-positioned patch, estimates only per-channel high-pass RMS (amplitude and color balance), and exposes grain cell size and softness as manual Tweaking controls (`size`, `softness`). Transparent or flat areas of the noise source yield `rms = 0`, so no grain is added (matching AE's no-sampling-from-transparent-samples behavior). Source Frame and automatic/manual sample selection are not available; the supplied noise source image is always used.

## Grain synthesis and application

- **Synthesis:** the same deterministic hash value-noise grain as Add Grain. Effective cell size `esize = max(0.25, size)` px; per channel `cpx_c = max(0.1, esize * channel_size_c)`; softness `sf = clamp(softness/100, 0, 1)`; aspect `asp = max(aspect_ratio, 0.05)`. Grain noise coordinates `u = (x+0.5)/(cpx*asp) + 17`, `v = (y+0.5)/cpx + 9`; hash corners `hash3(cx + sd*0.731 + 3.1, cy + sd*0.517 + 7.7, slice*1.37 + sd*0.211 + 0.5) * 2 - 1`; fade `mix(t, t^2(3-2t), sf)`; softness mixes the crisp layer with a 2x larger layer (seed + 19) by `sf`. Channel seeds `seed + 0, +7.3, +15.9`, `seed = random_seed*3.17 + 1`. Channel values are multiplied by `w_c * channel_intensity_c` (w_c is the sampled channel weight). **Monochromatic** uses one scalar grain at `esize` and ignores sampled channel weights and Channel Intensities.
- **Color:** colored grain: `n_c = mix(lum, n_c, saturation)` where `lum = (n_r+n_g+n_b)/3` (saturation 0 = luminance-only, 1 = sampled color balance, 2 = exaggerated). Then tint weighting with `tn_c = tint_c / max(tint_r, tint_g, tint_b, 0.0001)`, `ta = tint_amount/100`: `n_c *= mix(1, tn_c, ta)`. Monochromatic: `n_c = n_scalar * mix(1, tint_c, ta)` (black-to-white at Tint Color #ffffff, mixed toward black-to-Tint-Color).
- **Animation:** `t = frame * animation_speed`; slice `round(t)` or, with Animate Smoothly, crossfade of slices `floor(t)` and `floor(t)+1` by `t - floor(t)`. Random Seed selects one of 100 variations (0..99).
- **Application:** per channel with destination straight value `b` and `m = clamp(midpoint, 0.01, 0.99)`: tonal kernels `k_shadow = clamp(1 - b/m, 0, 1)`, `k_high = clamp((b-m)/(1-m), 0, 1)`, `k_mid = clamp(1 - k_shadow - k_high, 0, 1)`; `w = (k_shadow*shadows + k_mid*midtones + k_high*highlights) * channel_balance` (normalized); delta `d_c = n_c * A * w`. Blending Mode: **Film** `b + d*(1 - 0.55b)`; **Multiply** `b*(1 + d)`; **Add** `b + d`; **Screen** `1 - (1-b)*(1-|d|)` (always brighter); **Overlay** `b + d*4b(1-b)` (midtones full, shadows/highlights reduced). Result clamped to 0..1 and re-premultiplied by source alpha.
- **Blend With Original:** matte `M = use_matte ? clamp(matte_red, 0, 1) : 1`; `k = clamp((blend_with_original/100) * M, 0, 1)`; final straight color `mix(processed, source, k)`. Amount 0 = full effect, 100 keeps white matte areas original while black matte areas are always processed.

## Viewing modes

- **Final Output:** the matched-grain frame.
- **Preview:** matched grain only inside the rectangle centered at `preview_center * (width, height)` of size `preview_width x preview_height` px (source outside; optional 1 px Box Color outline inside the border).
- **Blending Matte:** opaque grayscale of the blend matte `M` (white = blended toward original, black = always processed).
- **Noise Samples:** opaque visualization of the noise source dimmed to 35% with a filled white square of size `sample_size` px centered at the sample position, marking the sampled patch.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| sample_position | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the sampled grain patch in normalized layer coordinates (0..1). The noise source input is assumed to share the layer dimensions and is sampled 1:1 at layer pixel coordinates. |
| sample_size | int | 24 | 8..64 (pixels) | Side length in pixels of the square grain patch sampled from the Noise Source layer (default 24, matching the 24x24 px grain sample squares). 8 fixed analysis quads are distributed uniformly over the patch. |
| compensate_for_existing_noise | float | 0 | 0..100 (percent) | Estimates the destination layer grain variance from 8 fixed analysis quads across the source and subtracts that fraction from the sampled noise variance before synthesis (effective RMS = sqrt(max(sampled_var - comp*dest_var, 0))). 0 adds the full sampled grain; 100 adds only enough grain to reach the sampled variance. |
| intensity | float | 1 | 0..5 (x) | Multiplier on the synthesized grain amount derived from the sampled grain RMS (sampled amount = clamp(5.5 * sampled RMS, 0..1)). |
| size | float | 2 | 0.25..20 (pixels) | Cell size of the synthesized matching grain in pixels (NinoCut approximates the grain correlation length with this manual control instead of measuring autocorrelation). |
| softness | float | 25 | 0..100 (percent) | Softness of the synthesized grain: 0 is crisp cell grain, higher values mix toward a twice-as-large diffuse grain layer. |
| aspect_ratio | float | 1 | 0.1..4 | Width of the grain over a constant height of 1; above 1 stretches horizontally, below 1 squashes it. |
| channel_intensity_red | float | 1 | 0..2 (x) | Extra amount multiplier for red on top of the sampled red channel weight (unavailable when Monochromatic is on). |
| channel_intensity_green | float | 1 | 0..2 (x) | Extra amount multiplier for green on top of the sampled green channel weight (unavailable when Monochromatic is on). |
| channel_intensity_blue | float | 1 | 0..2 (x) | Extra amount multiplier for blue on top of the sampled blue channel weight (unavailable when Monochromatic is on). |
| channel_size_red | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for red. |
| channel_size_green | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for green. |
| channel_size_blue | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for blue. |
| monochromatic | bool | false | bool | Single-tint scalar grain (ignores sampled channel weights and Channel Intensities); black-to-white by default, shifted toward Tint Color by Tint Amount. |
| tint_amount | float | 0 | 0..100 (percent) | Depth of the color shift toward Tint Color (mono: black-to-white toward black-to-Tint Color; color: per-channel weighting toward the normalized Tint Color). |
| tint_color | color | "#ffffff" | color | Color the synthesized noise shifts toward (default white leaves mono grain black-to-white). |
| saturation | float | 1 | 0..2 (x) | Color vividness multiplier on the synthesized grain: 0 makes it luminance-only, 1 keeps the sampled channel weights, values above 1 exaggerate sampled channel differences. |
| blending_mode | enum | "Film" | Film, Multiply, Add, Screen, Overlay | How the synthesized grain combines with the destination pixel: Film (embedded film-like grain that affects darker colors more: base + delta*(1 - 0.55*base)), Multiply (base*(1 + delta)), Add (base + delta), Screen (always brighter: 1 - (1-base)*(1-/delta/)), Overlay (less grain in shadows/highlights, full in midtones: base + delta*4*base*(1-base)). |
| shadows | float | 100 | 0..200 (percent) | Grain amount in shadow areas (100 = full weight, 0 = none). |
| midtones | float | 100 | 0..200 (percent) | Grain amount in midtone areas (triangular kernel peaking at Midpoint). |
| highlights | float | 100 | 0..200 (percent) | Grain amount in highlight areas. |
| midpoint | float | 0.5 | 0..1 | Midpoint of the tonal range for grain application (0.5 = centered). |
| channel_balance_red | float | 100 | 0..200 (percent) | Per-channel balance multiplier on the tonal grain weight for red. |
| channel_balance_green | float | 100 | 0..200 (percent) | Per-channel balance multiplier for green. |
| channel_balance_blue | float | 100 | 0..200 (percent) | Per-channel balance multiplier for blue. |
| animation_speed | float | 1 | 0..5 (x) | Grain frame rate as a multiple of the destination frame rate: 1 changes grain every frame, lower values change slower, 0 makes the grain stationary. |
| animate_smoothly | bool | false | bool | Crossfades between neighboring generated grain slices when the fractional animation time is non-zero. |
| random_seed | int | 0 | 0..99 | Picks one of 100 variations of the synthesized grain pattern for the same frame. |
| blend_with_original | float | 0 | 0..100 (percent) | 0 = full synthesized grain, 100 = original source where the matte is white; black matte areas are always processed. Without Use Matte the whole layer acts as white matte. |
| use_matte | bool | false | bool | When on, the optional matte input (red channel) modulates Blend With Original: effective blend = amount * matte. |
| viewing_mode | enum | "Final Output" | Final Output, Preview, Blending Matte, Noise Samples | Final Output renders the matched-grain frame. Preview limits the effect to the preview rectangle (source outside, optional 1 px box outline). Blending Matte shows the blend matte grayscale. Noise Samples shows the noise source dimmed to 35% with a white square marking the sampled patch. |
| preview_center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the Preview viewing region in normalized layer coordinates. |
| preview_width | float | 200 | 16..8192 (pixels) | Width of the Preview viewing region in pixels. |
| preview_height | float | 200 | 16..8192 (pixels) | Height of the Preview viewing region in pixels. |
| show_box | bool | true | bool | Draws a 1 px Box Color outline around the Preview region. |
| box_color | color | "#ffffff" | color | Outline color of the Preview region box. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| noise_source | image | yes | Noise Source layer (`--effect-input noise_source=<image>`). Required; grain statistics are sampled from 8 analysis quads over a sample_size patch. Sampled 1:1 in native pixel space; pre-size it to the layer and keep it opaque. |
| matte | matte | no | Optional blend matte (`--effect-input matte=<image>`), used when `use_matte` is on (red channel, bilinear, clamped). Missing input samples as 0. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| default | Sampled grain synthesized at 2 px cell size, 25% softness, amount from the sampled RMS, Film blend. | sample_position=[0.5,0.5], sample_size=24, compensate_for_existing_noise=0, intensity=1, size=2, softness=25, aspect_ratio=1, monochromatic=false, saturation=1, tint_amount=0, blending_mode="Film", shadows=100, midtones=100, highlights=100, midpoint=0.5, animation_speed=1, animate_smoothly=false, random_seed=0, blend_with_original=0, viewing_mode="Final Output" |
| film_soft_color | Softer 2.4 px color grain with boosted saturation and blue intensity. | size=2.4, softness=45, intensity=1, saturation=1.2, channel_intensity_blue=1.2, blending_mode="Film", random_seed=1 |
| fine_mono | Fine monochromatic grain at 1.4 px and 15% softness. | size=1.4, softness=15, intensity=1.1, monochromatic=true, tint_amount=0, tint_color="#ffffff", blending_mode="Film", random_seed=2 |
| heavy_grain | Heavier 2.6 px grain at 1.6x intensity and 1.3x saturation. | size=2.6, softness=30, intensity=1.6, saturation=1.3, blending_mode="Film", random_seed=3 |
| compensated_clean | Full compensation for existing destination noise. | compensate_for_existing_noise=100, intensity=1, size=2, softness=25, blending_mode="Film", random_seed=4 |
| overlay_midtones | Overlay application weighted to midtones. | blending_mode="Overlay", shadows=50, midtones=150, highlights=50, intensity=1.2, size=2, softness=25 |
| still_seeded | Stationary grain with seed 7 and 2.2 px cells. | animation_speed=0, random_seed=7, intensity=1.2, size=2.2, softness=25 |
| smooth_slow_grain | Slowly changing grain at 0.35x frame rate with smooth crossfades. | animation_speed=0.35, animate_smoothly=true, softness=40, intensity=1, size=2 |
| tinted_warm | Warm #ffc080 tinted grain with reduced saturation. | tint_color="#ffc080", tint_amount=55, saturation=0.6, intensity=1.1, size=2, softness=25 |
| half_blend | Synthesized grain blended 50% back toward the original source. | blend_with_original=50, use_matte=false, intensity=1.2, size=2, softness=25 |
| noise_samples_view | Noise Samples viewing mode showing the 24 px sampled patch box over the dimmed noise source. | viewing_mode="Noise Samples", sample_position=[0.3,0.4], sample_size=24 |
| preview_patch | Preview viewing mode limited to a 32x32 px white-bordered box in the center. | viewing_mode="Preview", preview_center=[0.5,0.5], preview_width=32, preview_height=32, show_box=true, box_color="#ffffff", size=2, softness=25 |
| corner_samples | Samples the upper-left area with 100% compensation and 1.25x intensity. | sample_position=[0.25,0.3], sample_size=24, compensate_for_existing_noise=100, intensity=1.25, size=2, softness=25 |

## Defaults, limitations and fidelity notes

- NinoCut defaults: Sample Position [0.5, 0.5], Sample Size 24 px, Compensate for Existing Noise 0%, Intensity 1, Size 2 px, Softness 25%, Aspect Ratio 1, Channel Intensities 1, Channel Sizes 1, Monochromatic off, Tint Amount 0, Tint Color `#ffffff`, Saturation 1, Blending Mode `Film`, Shadows/Midtones/Highlights 100%, Midpoint 0.5, Channel Balance 100% each, Animation Speed 1, Animate Smoothly off, Random Seed 0, Amount 0, Use Matte off, Viewing Mode `Final Output`, Preview Center [0.5,0.5], Preview Width/Height 200 px, Show Box on, Box Color `#ffffff`.
- **Omitted AE layer-picker features:** Automatic/Manual sample selection, Number of Samples, Source Frame, sample box outline color for the sample grid, Compensation Sample Points, color-matching matte (Matching Color, Invert Match, Matching Tolerance, Match Color Using, Matching Softness), Mask Layer / If Mask Size Differs / Combine Match and Mask, Blur Matte. The optional `matte` image input replaces the mask layer for Blend With Original. Viewing Mode shows one sampled patch box instead of automatic multiple sample boxes.
- Unlike AE, grain size/softness are not measured from the noise source; they are manual Tweaking controls.
- Alpha is preserved; transparent source pixels stay transparent.

## Limits and fuel

- Two fixed loops of 8 iterations (noise source sampling; destination compensation only when Compensate > 0), each with 12 nearest-filtered input samples (4-pixel quads x 3 channels). Grain synthesis itself is closed-form (up to 3 channels x 2 softness taps x 2 temporal slices).
- Deterministic per pixel, frame, seed and parameters; RGBA8 output.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.match_grain `
  --effect-input noise_source=noise_patch.png `
  --effect-preset film_soft_color --session-id <ID> --json
```
