# BCC Chroma Key

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_chroma_key` (BCC Key and Blend remake, catalog slug `bcc_chroma_key`, type effect).

## Clean-room note and fuel

BCC Chroma Key (Continuum 2027, BCC Key and Blend category) is documented for compositing camera footage shot against a blue, green or red screen backdrop, with an optional replacement background video or still. The public control list has 15 controls in 3 groups: Output, Density, Balance, Lightness, Color, Red/Green/Blue weights, Spill Ratio, Tone Mix, Tone Range, Crop Top-Left and Crop Bot-Right. Internal math, defaults and ranges are undocumented; every formula, default, bound and preset here is a clean-room choice derived only from those control descriptions. No vendor code, presets or stock data were used.

Fuel: one shader, at most 2 source taps and 4 background taps per pixel, no loops, no passes. Neutral early-outs skip the crop/spill branch when both Spill Ratio and Tone Mix are 0 (or alpha is 0) and skip background sampling when no `background` input is supplied.

## Behavior and formulas

1. **Straight source**: unpremultiply source RGB by alpha (`rgb / a`, 0 when `a = 0`).
2. **Weighted chroma distance**: multiply source RGB and `key_color` RGB component-wise by the Red/Green/Blue weights, compute Rec.709 luma `Y = 0.2126R + 0.7152G + 0.0722B` and chroma vector `(Cb, Cr) = (B - Y, R - Y)`. With key chroma length `|K| > 0.001`, `dist = |C_pixel - C_key| / |K|` (0 = exact key color, ~1 = neutral gray). A neutral key (`|K| <= 0.001`) falls back to weighted RGB Euclidean distance `/ sqrt(3)`. Matte base `= smoothstep(0.06, 0.62, dist)`.
3. **Density / Balance / Lightness**: `D, B, L` are the controls divided by 100. Pivot `p = 0.5 + 0.25*B`; gain `g = 1 + 2*D` for `D >= 0`, `g = 1 / (1 - 2*D)` for `D < 0` (clamped naturally to the 0..1 matte); `m1 = clamp((base - p) * g + p, 0, 1)`; `matte = clamp(m1 - 0.5*L*(1 - 0.25*B), 0, 1)`. Positive Density increases contrast (transparent becomes more transparent, opaque more opaque), positive Lightness makes the whole matte more transparent, Balance shifts the pivot and scales the lightness influence.
4. **Crop gate**: Crop Top-Left / Bot-Right are normalized frame coordinates (0..1, clamped and min/max-ordered); spill and tone controls apply only to pixels whose center `((x+0.5)/width, (y+0.5)/height)` lies inside the rectangle.
5. **Spill suppression**: using unweighted straight RGB, `proj = (Cb*Kcb + Cr*Kcr) / |K|`, `ratio = clamp(proj/|K|, 0, 1)`, chroma scale `= 1 - (spill_ratio/100)*ratio`. Chroma is scaled toward neutral, then RGB is reconstructed from the preserved luma (`R = Y + Cr'`, `B = Y + Cb'`, `G = (Y - 0.2126R - 0.0722B)/0.7152`), clamped 0..1.
6. **Tone Mix / Tone Range**: `R` is Tone Range/100; `tmask = (1 - smoothstep(R - 0.08, R + 0.08, Y)) * tone_mix/100`; despilled RGB is mixed toward `key_color` by `tmask`. Lower Tone Range protects brighter tones (e.g. flesh) from the key-color tint.
7. **Composite**: keyed alpha `oa = source_alpha * matte`; premultiplied keyed foreground `(fr,fg,fb) * oa`. If the optional `background` input is supplied it is read nearest (unpremultiplied RGBA8) and composited `over`: `fg + bg*(1 - oa)`, alpha `oa + bg_a*(1 - oa)`. Without a background input, the keyed foreground is output over transparency.
8. **Output views**: `Show Matte` writes the matte as opaque grayscale (alpha 1), ignoring Mix with Original. `Composite` blends the composite back toward the original premultiplied source by `mix_with_original/100`.
9. **Early-outs**: dead source pixels skip spill/tone; neutral key chroma skips chroma-based despill/tone; the whole crop branch is skipped when both Spill Ratio and Tone Mix are 0.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| output | enum | "Composite" | Composite, Show Matte | Effect Controls | Composite = keyed foreground (optionally over the background input); Show Matte = key matte as opaque grayscale (white = kept). |
| key_color | color | "#00b140" | color | Effect Controls | Screen color to key out (default chroma green; blue #0047bb, red #ff0000, or custom). Neutral keys use weighted RGB distance. |
| density | float | 0 | -100..100 (%) | Effect Controls | Matte contrast around the balance pivot; positive pushes transparent/opaque apart, negative compresses toward semi-transparency. |
| balance | float | 0 | -100..100 (%) | Effect Controls | Moves the pivot (0.5 + 0.25*B) and scales lightness influence (1 - 0.25*B), favoring density or lightness. |
| lightness | float | 0 | -100..100 (%) | Effect Controls | Positive makes the whole matte more transparent; negative makes it more opaque. |
| color_weight_red | float | 1 | 0..4 (x) | Color Weight | Red weight in the weighted key/pixel chroma vectors. |
| color_weight_green | float | 1 | 0..4 (x) | Color Weight | Green weight in the weighted key/pixel chroma vectors. |
| color_weight_blue | float | 1 | 0..4 (x) | Color Weight | Blue weight in the weighted key/pixel chroma vectors. |
| spill_ratio | float | 100 | 0..100 (%) | Spill Suppression | Amount of key-aligned chroma removed from the foreground inside the crop rectangle. 0 disables despill. |
| tone_mix | float | 0 | 0..100 (%) | Spill Suppression | Adds key color back into foreground tones inside the crop rectangle. 0 disables tone mixing. |
| tone_range | float | 50 | 0..100 (%) | Spill Suppression | Luma cutoff for Tone Mix: tones below cutoff - 8% get the tint, tones above cutoff + 8% are protected, 16% smooth transition. |
| crop_top_left | vec2 | [0,0] | vec2 | Spill Suppression | Upper-left corner of the spill-suppression rectangle in normalized frame coordinates. |
| crop_bot_right | vec2 | [1,1] | vec2 | Spill Suppression | Bottom-right corner of the spill-suppression rectangle in normalized frame coordinates. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends Composite back toward the original premultiplied source (100 = original untouched). Ignored by Show Matte. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented compatibility control; all options use the same deterministic f32 RGBA8 path. |

## Presets

| Preset | Description |
| --- | --- |
| green_screen_default | Balanced chroma-green key, neutral matte, full spill suppression over the full frame. |
| blue_screen_clean | Chroma-blue key with +20 Density, +15 Balance, mild Tone Mix 15 at Tone Range 45. |
| red_screen | Red screen key with +15 Density, green weight 1.2 and Spill Ratio 90. |
| transparent_matte_inspect | Show Matte output for tuning Density/Balance/Lightness. |
| soft_edges_balance | Negative Density (-35), positive Balance (40) and Lightness (8) keep soft edges and shadows. |
| crop_spill_only | Spill suppression and tone tint restricted to the right half of the frame. |

## Inputs and output

Implicit `source` plus optional `background` (`role: background`, `required: false`, sampled nearest). Without `background` the keyed foreground is output over transparency. Output is `rgba8`, `dimensions: same`, premultiplied RGBA.

## Caps, approximations, and fuel

- **Clean-room matte model**: the vendor chroma-distance, density/balance/lightness curves and thresholds are unpublished. This plugin uses a weighted YCbCr chroma-vector distance with a smoothstep base and the explicit density/balance/lightness formulas above. It is not a Primatte/studio keyer and has no garbage mattes, edge-color decontamination, motion tracking or Mocha/PixelChooser masking.
- **Spill and tone**: despill is a chroma-projection toward the key's neutral axis (works for green, blue, red and custom chromatic keys) and Tone Mix is a luma-windowed tint toward `key_color`; Tone Range semantics (protecting higher luma tones) are a clean-room interpretation of the documented "restore original color to flesh areas" note.
- **Documented control list adapted to NinoCut**: Color is exposed as `key_color`, Red/Green/Blue as three `color_weight_*` floats, Crop corners as normalized `vec2` frame coordinates. `mix_with_original` implements the category shared control; `gpu_rendering` is compatibility-only.
- **Ranges/defaults/presets**: all are clean-room choices; the public docs state no numeric defaults or ranges.
- **Edges**: center coordinates are clamped; background sampling is nearest; foreground color reconstruction is clamped to 0..1 per channel.
- **Fuel**: single shader, ≤ 2 source taps + 4 background taps per pixel, no passes or loops; effective budget at 1920x1080 is the 2B cap and usage is tiny.
