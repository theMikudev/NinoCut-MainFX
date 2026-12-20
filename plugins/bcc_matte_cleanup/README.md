# BCC Matte Cleanup

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_matte_cleanup` (BCC Key and Blend remake, catalog slug `bcc_matte_cleanup`, type effect).

## Clean-room note and fuel

BCC Matte Cleanup (Continuum 2027, BCC Key and Blend category) is documented as a filter for repairing imperfect mattes (also usable for matte effects), with 11 controls/notes in 1 group: Output (Composite / Show Matte), Blend, Choke, Black, White, Spread, Gain, Region of Interest Top-Left and Bot-Right. Documented intent: Blend is the amount of blur applied to the matte after level adjustments; Choke sets the size of the opaque portion, with positive values expanding opaque areas and negative values contracting them; Black and White treat alpha values below/above them as pure transparent/opaque; Spread sets the edge-area width for level adjustments; Gain is the maximum variance permitted within the edge area before Black/White are tested, and increasing Gain heightens the effect of Black/White. Internal formulas, defaults and ranges are unpublished. Every formula, constant, bound and preset here is a clean-room choice; no vendor code, presets or data were used.

Fuel: 6 compact passes plus shader. Worst case per pixel: stage 1 = 5 nearest matte taps; choke = up to 3 taps per axis for |choke| < 2 px or 5 taps per axis otherwise (10 max); blur = 3 bilinear taps per axis (6 max); shader = source RGBA + optional matte alpha. Early-outs: spread < 0.5 skips neighbor taps; |choke| < 0.5 copies one tap; blend < 0.25 copies one tap; missing matte input reads source alpha instead.

## Behavior and formulas

1. **Input matte** `m`: alpha of the optional `matte` input when supplied, else source alpha.
2. **Levels (Local Levels pass)**:
   - `black = Black/100`, `white = White/100`; if `white <= black + 0.0001` then `white = black + 0.004`.
   - Spread `s = Spread px`. If `s >= 0.5`, sample 5 nearest matte taps (center + left/right/up/down at ±s) to get local min `mn` and max `mx`; otherwise `mn = mx = m`.
   - Variance weight `w = (Gain/100) * clamp(2*(mx - mn), 0, 1)`. Local thresholds `b_loc = mix(black, mn, w)`, `w_loc = mix(white, mx, w)`. Level `= clamp((m - b_loc) / max(w_loc - b_loc, 0.0001), 0, 1)`.
   - Uniform areas have zero variance, so only the global Black/White thresholds apply; edges get local threshold adaptation whose strength is set by Gain ("heightens the effect of changes to Black and White").
3. **Choke (horizontal then vertical passes)**: positive Choke expands opaque areas (separable local max), negative contracts them (local min); `r = |choke|`. For `r < 2`: 3 bilinear taps per axis at `-r, 0, +r`. For `r >= 2`: 5 bilinear taps per axis at `-r, -r/2, 0, +r/2, +r`. Horizontal then vertical min/max yields a square/Chebyshev-shaped bounded morphology. `r < 0.5` skips.
4. **Blend (horizontal then vertical passes)**: separable 3-tap bilinear blur with weights 0.25, 0.5, 0.25 at step `max(0.5, blend*0.5)` px; `blend < 0.25` skips. Applied after levels and choke.
5. **Region of Interest**: normalized corners (clamped, min/max ordered); pixels whose center lies inside the rectangle receive the cleaned matte, outside pixels keep the original input matte.
6. **Output**: `Show Matte` writes the combined matte as opaque grayscale (alpha 1). `Composite` unpremultiplies the source, premultiplies straight RGB by the combined matte, and mixes toward the original premultiplied source (and original source alpha) by `mix_with_original/100`.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| output | enum | "Composite" | Composite, Show Matte | Effect Controls | Composite = apply cleaned matte to source RGB; Show Matte = cleaned matte as opaque grayscale. |
| blend | float | 0 | 0..20 (pixels) | Effect Controls | Post-level blur amount: separable 3-tap bilinear (0.25/0.5/0.25) at step max(0.5, blend*0.5); < 0.25 skips. |
| choke | float | 0 | -20..20 (pixels) | Effect Controls | Opaque-area size: positive expands opaque (max), negative contracts (min); 3 taps/axis for |choke| < 2, 5 taps/axis at spacing |choke|/2 otherwise; < 0.5 skips. |
| black | float | 0 | 0..100 (% alpha) | Levels | Alpha treated as pure transparent (0). Maps to 0; local threshold adapts toward local min with Spread/Gain. |
| white | float | 100 | 0..100 (% alpha) | Levels | Alpha treated as pure opaque (1). Nudged to black + 0.004 if it is not above black. |
| spread | float | 2 | 0..10 (pixels) | Levels | Edge-area radius for local min/max (5 nearest taps at ±spread); < 0.5 uses global levels only. |
| gain | float | 50 | 0..100 (%) | Levels | Edge-variance weight: (gain/100) * clamp(2*(max - min), 0, 1); 0 = global thresholds, higher = stronger local Black/White adaptation. |
| region_of_interest_top_left | vec2 | [0,0] | vec2 | Region | Upper-left corner of the cleanup rectangle in normalized frame coordinates (0..1). |
| region_of_interest_bot_right | vec2 | [1,1] | vec2 | Region | Bottom-right corner of the cleanup rectangle in normalized frame coordinates (0..1). |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Blends Composite back toward the original premultiplied source (100 = original untouched); ignored by Show Matte. |

## Presets

| Preset | Description |
| --- | --- |
| light_cleanup | Black 5, White 95, Spread 2, Gain 40, Blend 1, Choke 0. |
| fill_holes | Choke +2 (expands opaque), Blend 0.5, Black 10, White 90, Spread 3, Gain 65. |
| shrink_fringe | Choke -1.5 (contracts), Blend 1.5, Black 2, White 98, Spread 2, Gain 50. |
| hard_threshold_matte | Show Matte, Black 25, White 75, Spread 0, Gain 0, no Choke/Blend. |
| edge_boost | Spread 4, Gain 100, Black 15, White 85, no Choke/Blend. |
| soft_feather | Blend 6, Choke -0.5, Black 0, White 100, Spread 2, Gain 30. |
| roi_cleanup_inspect | Show Matte, Choke +1, Spread 2, Gain 60, Black 10, White 90, ROI [0,0]..[0.6,0.6]. |

## Inputs and output

Implicit `source` plus optional `matte` (`role: matte`, `required: false`). When present, the matte input alpha is cleaned and restored outside the ROI; source RGB is used for Composite. Output is `rgba8`, `dimensions: same`, premultiplied RGBA.

## Caps, approximations, and fuel

- **Clean-room levels model**: the vendor does not publish how Spread and Gain build local thresholds. This plugin uses a 5-tap nearest local min/max, a variance weight `(Gain/100)*clamp(2*(max-min),0,1)` and a linear remap between local Black/White thresholds. It reproduces the documented behavior (thresholds act globally on flat areas and adapt over the Spread edge area as Gain rises) but is not the vendor algorithm.
- **Choke notation**: positive expands opaque areas and negative contracts, matching the documented BCC Matte Cleanup wording (unlike choke-style filters where positive shrinks). Ranges are clean-room caps (-20..20 px); the 5-tap decimated morphology approximates larger radii; separable min/max produces square-shaped structuring elements.
- **Blend**: a compact 3-tap separable Gaussian-like blur at step `max(0.5, blend*0.5)`, not an exact Gaussian of sigma = blend; cap 0..20 px.
- **Documented control list**: Black, White, Blend and Choke are exposed as numeric sliders (percent alpha / pixels) because NinoCut has no native scrubbed alpha-threshold control. `mix_with_original` and the optional `matte` input are NinoCut practical extensions (category shared control and matte-layer support); ROI has no blend feather (none documented). Defaults, bounds and presets are clean-room.
- **Fuel**: 6 compact passes + shader; worst-case ~25 taps per pixel with early-outs skipping unused stages; deterministic RGBA8.
