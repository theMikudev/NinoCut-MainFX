# Add Grain

NinoCut MainFX effect `com.themikudev.mainfx.add_grain`, ported from After Effects 27.0.1 Noise & Grain -> Add Grain (catalog `fx-native-add-grain`). Output is `rgba8`, same dimensions, premultiplied RGBA (source alpha is preserved).

Add Grain synthesizes new film-like noise from presets instead of sampling grain from footage. NinoCut implements the documented control groups: Preset (film stock character), Tweaking (Intensity, Size, Softness, Aspect Ratio, Channel Intensities, Channel Size), Color (Monochromatic, Tint Amount, Tint Color, Saturation), Application (Blending Mode: Film, Multiply, Add, Screen, Overlay; Shadows, Midtones, Highlights, Midpoint, Channel Balance), Animation (Animation Speed, Animate Smoothly, Random Seed), Blend With Original with an optional matte input, and Viewing Mode with a configurable preview region. Adobe does not publish numeric defaults, the preset names of the Preset menu, or the internal grain algorithm; everything below is the explicit NinoCut definition.

## Grain synthesis (explicit NinoCut formula)

- **Stock presets (`preset`):** each preset supplies base cell size `ps` (px), base amount `pa`, base softness `psoft` (0..1) and base saturation `psat`:
  **Default** `ps=2.0, pa=0.16, psoft=0.20, psat=0.55`; **Film 8mm** `3.2, 0.24, 0.45, 0.45`; **Film 16mm** `2.2, 0.20, 0.30, 0.40`; **Film 35mm** `1.5, 0.14, 0.18, 0.35`. Tweaking parameters are multipliers relative to the preset (1.0 leaves the preset property unchanged).
- **Effective values:** grain cell size `esize = max(0.25, ps * size)` px; amount `A = pa * intensity`; softness `sf = clamp(psoft * softness, 0, 1)`; aspect `asp = max(aspect_ratio, 0.05)`. Per channel `c in {R,G,B}`: cell `cpx_c = max(0.1, esize * channel_size_c)`.
- **Grain field:** 2D value noise on the grain-cell grid with hash values `h = hash3(cx + sd*0.731 + 3.1, cy + sd*0.517 + 7.7, slice*1.37 + sd*0.211 + 0.5) * 2 - 1` in -1..1. Coordinates are `u = (x + 0.5)/(cpx*asp) + 17, v = (y + 0.5)/cpx + 9`; interpolation fade `mix(t, t^2(3-2t), sf)`. Softness `sf > 0.01` mixes the crisp grain with a twice-as-large grain layer (`cpx*2` coordinates, seed `sd+19`, same fade) by factor `sf`; softness 0 uses the crisp layer with linear fade.
- **Per-channel values:** channel seeds are `seed + 0, +7.3, +15.9` with `seed = random_seed*3.17 + 1`; each channel value is multiplied by its Channel Intensity (default 1). **Monochromatic** computes one scalar grain (using `esize` without Channel Size) for all channels.
- **Color:** for colored grain let `lum = (n_r+n_g+n_b)/3` and `sat = clamp(psat * saturation, 0, 2)`; `n_c = mix(lum, n_c, sat)` (saturation 0 -> neutral luminance grain, 1 -> preset colorfulness). Then tint weighting: with `tn_c = tint_c / max(tint_r, tint_g, tint_b, 0.0001)` and `ta = tint_amount/100`, `n_c *= mix(1, tn_c, ta)` (Tint Color white leaves the grain unchanged). For Monochromatic grain, `n_c = n_scalar * mix(1, tint_c, ta)`, so Tint Color white gives classic black-to-white grain and Tint Amount mixes it toward a black-to-Tint-Color gradient.
- **Animation:** `t = frame * animation_speed`. Without Animate Smoothly the slice is `round(t)` (stationary at speed 0, new random grain each frame at speed 1). With Animate Smoothly slices `floor(t)` and `floor(t)+1` are crossfaded by `t - floor(t)` (only enabled when the crossfade fraction is non-zero). Each slice reseeds all hash corners, so grain positions change per slice.

## Application formula

For each channel `c` with source straight value `b` (premultiplied source divided by source alpha, clamped 0..1) and midpoint `m = clamp(midpoint, 0.01, 0.99)`:

1. **Tonal kernels:** `k_shadow = clamp(1 - b/m, 0, 1)`, `k_high = clamp((b - m)/(1 - m), 0, 1)`, `k_mid = clamp(1 - k_shadow - k_high, 0, 1)` (triangular partition of unity peaking at 0, m and 1). Tone weight `w_c = (k_shadow*shadows + k_mid*midtones + k_high*highlights) * channel_balance_c` using normalized values (percent/100). Defaults (100 each, balance 100) give `w_c = 1` everywhere.
2. **Delta:** `d_c = n_c * A * w_c`.
3. **Blending Mode:**
   - **Film:** `b + d_c * (1 - 0.55*b)` (grain embedded; darker colors get more grain).
   - **Multiply:** `b * (1 + d_c)` (can lighten or darken because `d_c` is signed).
   - **Add:** `b + d_c`.
   - **Screen:** `1 - (1 - b) * (1 - |d_c|)` (always brighter than the original).
   - **Overlay:** `b + d_c * 4*b*(1 - b)` (less grain in shadows and highlights, full at midtones).
   The result is clamped to 0..1 and re-premultiplied by the original source alpha.
4. **Blend With Original (Amount):** matte `M = use_matte ? clamp(input_r("matte", x, y, 1, 0), 0, 1) : 1`; blend factor `k = clamp((blend_with_original/100) * M, 0, 1)`; final straight color `mix(processed, source, k)`. At Amount 0 the effect is at full strength; at Amount 100 white matte areas stay original and black matte areas are still processed. Without Use Matte the whole layer acts as white matte, so Amount is a direct mix back toward the original.

## Viewing modes

- **Final Output:** the processed frame described above.
- **Preview:** the processed frame only inside the rectangle centered at `preview_center * (width, height)` with size `preview_width x preview_height` px; outside the source is returned unchanged. With Show Box on, the outer 1 px band of the rectangle is drawn in Box Color (times source alpha).
- **Blending Matte:** opaque grayscale of the blend matte `M` (white = areas blended toward the original, black = always processed; white everywhere when Use Matte is off).
- **Noise Samples:** opaque grayscale of the raw generated grain `clamp(0.5 + 0.35*(n_r+n_g+n_b)/3, 0, 1)`, centered at mid-gray (NinoCut approximation of the 24x24 px sample squares AE displays for grain sampling).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| preset | enum | "Default" | Default, Film 8mm, Film 16mm, Film 35mm | Film stock preset that supplies the base grain character: base cell size, base amount, base softness and base saturation. Default: 2.0 px, amount 0.16, softness 20%, saturation 0.55; Film 8mm: 3.2 px, 0.24, 45%, 0.45; Film 16mm: 2.2 px, 0.20, 30%, 0.40; Film 35mm: 1.5 px, 0.14, 18%, 0.35. Tweaking params are multipliers relative to the preset (1.0 leaves the preset property unchanged). |
| intensity | float | 1 | 0..5 (x) | Grain amount multiplier relative to the preset (1.0 leaves the preset amount unchanged). |
| size | float | 1 | 0.1..10 (x) | Grain cell size multiplier relative to the preset (effective size = preset size * Size pixels). |
| softness | float | 1 | 0..4 (x) | Grain softness multiplier relative to the preset; effective softness = clamp(preset softness * Softness, 0..1) mixes the crisp grain with a twice-as-large diffuse grain layer. |
| aspect_ratio | float | 1 | 0.1..4 | Width of the grain over a constant height of 1; values above 1 stretch the grain horizontally, below 1 squash it. |
| channel_intensity_red | float | 1 | 0..2 (x) | Per-channel grain amount multiplier for red (unavailable when Monochromatic is on). |
| channel_intensity_green | float | 1 | 0..2 (x) | Per-channel grain amount multiplier for green (unavailable when Monochromatic is on). |
| channel_intensity_blue | float | 1 | 0..2 (x) | Per-channel grain amount multiplier for blue (unavailable when Monochromatic is on). |
| channel_size_red | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for red. |
| channel_size_green | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for green. |
| channel_size_blue | float | 1 | 0.25..4 (x) | Per-channel grain size multiplier for blue. |
| monochromatic | bool | false | bool | Single-tint scalar grain; black-to-white by default, shifted toward Tint Color by Tint Amount. Saturation and Channel Intensities are ignored when on. |
| tint_amount | float | 0 | 0..100 (percent) | Depth of the color shift toward Tint Color. In Monochromatic mode mixes black->white toward black->Tint Color; otherwise weights each grain channel toward the normalized Tint Color. |
| tint_color | color | "#ffffff" | color | Color the added noise shifts toward (default white leaves mono grain black-to-white). |
| saturation | float | 1 | 0..2 (x) | Color vividness multiplier applied to the preset saturation: 0 removes color (grain becomes luminance-only), 1 keeps the preset saturation, 2 doubles it. Ignored when Monochromatic is on. |
| blending_mode | enum | "Film" | Film, Multiply, Add, Screen, Overlay | How the generated grain combines with the source pixel: Film (embedded film-like grain that affects darker colors more: base + delta*(1 - 0.55*base)), Multiply (base*(1 + delta)), Add (base + delta), Screen (always brighter: 1 - (1-base)*(1-/delta/)), Overlay (less grain in shadows/highlights, full in midtones: base + delta*4*base*(1-base)). |
| shadows | float | 100 | 0..200 (percent) | Grain amount in shadow areas relative to the per-pixel luminance kernels (100 = full weight, 0 = none). |
| midtones | float | 100 | 0..200 (percent) | Grain amount in midtone areas (triangular kernel peaking at Midpoint). |
| highlights | float | 100 | 0..200 (percent) | Grain amount in highlight areas. |
| midpoint | float | 0.5 | 0..1 | Midpoint of the tonal range for grain application (0.5 = centered, matching 127 in 8-bpc). |
| channel_balance_red | float | 100 | 0..200 (percent) | Per-channel balance multiplier on the tonal grain weight for red (NinoCut simplification of the shadow/midtone/highlight channel matrix). |
| channel_balance_green | float | 100 | 0..200 (percent) | Per-channel balance multiplier for green. |
| channel_balance_blue | float | 100 | 0..200 (percent) | Per-channel balance multiplier for blue. |
| animation_speed | float | 1 | 0..5 (x) | Grain frame rate as a multiple of the destination frame rate: 1 changes grain every frame, lower values change slower, 0 makes the grain stationary. |
| animate_smoothly | bool | false | bool | Crossfades between the two neighboring generated grain slices when Animation Speed is not an integer; matters mostly when Animation Speed is below 1. |
| random_seed | int | 0 | 0..99 | Picks one of 100 grain pattern variations for the same frame. |
| blend_with_original | float | 0 | 0..100 (percent) | 0 = full grain, 100 = original source in areas where the matte is white; black matte areas are always processed. Without Use Matte the whole layer counts as white matte. |
| use_matte | bool | false | bool | When on, the optional matte input (red channel) modulates Blend With Original: effective blend = amount * matte. |
| viewing_mode | enum | "Final Output" | Final Output, Preview, Blending Matte, Noise Samples | Final Output renders the processed frame. Preview renders the effect only inside the preview rectangle (source outside, optional 1 px box outline). Blending Matte shows the blend matte grayscale (white = blended with original). Noise Samples shows the raw generated grain centered at mid-gray. |
| preview_center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the Preview viewing region in normalized layer coordinates. |
| preview_width | float | 200 | 16..8192 (pixels) | Width of the Preview viewing region in pixels. |
| preview_height | float | 200 | 16..8192 (pixels) | Height of the Preview viewing region in pixels. |
| show_box | bool | true | bool | Draws a 1 px Box Color outline around the Preview region. |
| box_color | color | "#ffffff" | color | Outline color of the Preview region box. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional blend matte supplied with `--effect-input matte=<image>`. Used only when `use_matte` is on (red channel, bilinear, clamped). A missing input samples as 0. |

## Presets

| Preset | Description | Key Values |
| --- | --- | --- |
| default | Default film preset with balanced Film grain. | preset="Default", intensity=1, size=1, softness=1, aspect_ratio=1, blending_mode="Film", shadows=100, midtones=100, highlights=100, midpoint=0.5, animation_speed=1, animate_smoothly=false, random_seed=0, blend_with_original=0, viewing_mode="Final Output" |
| film_8mm | Coarse 3.2 px Film 8mm grain with extra softness. | preset="Film 8mm", intensity=1, size=1, softness=1.1, blending_mode="Film", random_seed=1 |
| film_16mm | Medium 2.2 px Film 16mm grain with slightly boosted saturation. | preset="Film 16mm", intensity=1, size=1, softness=1, saturation=1.05, blending_mode="Film", random_seed=2 |
| film_35mm | Fine 1.5 px Film 35mm grain. | preset="Film 35mm", intensity=1, size=1, softness=1, blending_mode="Film", random_seed=3 |
| fine_mono_35mm | Monochromatic Film 35mm grain at 0.8x size. | preset="Film 35mm", intensity=1.1, size=0.8, monochromatic=true, tint_amount=0, tint_color="#ffffff", blending_mode="Film", random_seed=4 |
| heavy_color | Stronger, coarser, more saturated color grain with extra blue. | preset="Film 8mm", intensity=1.5, size=1.3, softness=1.2, saturation=1.6, channel_intensity_blue=1.3, blending_mode="Film", random_seed=5 |
| midtones_only | Overlay grain weighted to the midtones only. | preset="Default", intensity=1.3, blending_mode="Overlay", shadows=0, midtones=160, highlights=0, midpoint=0.5, random_seed=6 |
| soft_screen_motion | Soft Screen grain changing at 0.4x frame rate with smooth crossfades. | preset="Default", intensity=1.6, size=1.2, softness=1.8, blending_mode="Screen", animation_speed=0.4, animate_smoothly=true, random_seed=7 |
| still_seed_overlay | Stationary grain with seed 12 overlaid and toned toward midtones. | preset="Film 16mm", blending_mode="Overlay", shadows=70, midtones=130, highlights=60, animation_speed=0, random_seed=12 |
| half_blend_original | Grain blended 50% back toward the original source. | preset="Default", intensity=1, blend_with_original=50, use_matte=false |
| tinted_sepia | Warm #ffb070 tinted, low-saturation monochrome-like grain. | preset="Default", intensity=1.1, saturation=0.4, tint_color="#ffb070", tint_amount=60, blending_mode="Film", random_seed=8 |
| preview_region | Preview viewing mode limited to a 32x32 px white-bordered box in the center. | preset="Film 16mm", viewing_mode="Preview", preview_center=[0.5,0.5], preview_width=32, preview_height=32, show_box=true, box_color="#ffffff" |
| noise_samples_view | Noise Samples viewing mode showing the raw generated grain. | preset="Default", intensity=1.2, viewing_mode="Noise Samples" |

## Defaults, limitations and fidelity notes

- Adobe documents no numeric defaults for these controls. NinoCut defaults: Preset `Default`, Intensity 1, Size 1, Softness 1, Aspect Ratio 1, Channel Intensities 1, Channel Sizes 1, Monochromatic off, Tint Amount 0, Tint Color `#ffffff`, Saturation 1, Blending Mode `Film`, Shadows/Midtones/Highlights 100%, Midpoint 0.5, Channel Balance 100% each, Animation Speed 1, Animate Smoothly off, Random Seed 0 (of 0..99 variations as documented), Amount 0, Use Matte off, Viewing Mode `Final Output`, Preview Center [0.5,0.5], Preview Width/Height 200 px (documented 200x200 preview area), Show Box on, Box Color `#ffffff`.
- The Preset menu in After Effects lists film stocks whose names are not published in the consulted sources; NinoCut defines four stock presets (Default, Film 8mm, Film 16mm, Film 35mm) with the base values above.
- AE's 3x3 Channel Balance (shadow/midtone/highlight per channel) is simplified to three per-channel balance multipliers so the parameter set stays compact.
- AE's color-matching matte (Matching Color, Invert Match, Matching Tolerance, Match Color Using, Matching Softness) and Mask Layer / Blur Matte / Combine Match and Mask are layer-picker features that cannot be expressed with NinoCut's single optional image input; they are replaced by the optional `matte` input plus `use_matte`. Blur Matte is not implemented.
- Grain only changes RGB; alpha is preserved. Transparent source pixels remain transparent.

## Limits and fuel

- Closed-form per-pixel hash evaluation, no loops. Colored grain evaluates at most 3 channels x 2 softness taps (only when softness > 0.01) x 2 temporal slices (only when Animate Smoothly has a non-zero fraction).
- Deterministic per pixel, frame, seed and parameters; RGBA8 output.

## Usage

```pwsh
ninocut render start project.json --output out.mp4 --frames 0:60 `
  --effect-plugin com.themikudev.mainfx.add_grain `
  --effect-preset film_16mm --session-id <ID> --json
```
