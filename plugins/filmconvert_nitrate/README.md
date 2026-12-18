# Nitrate

NinoCut MainFX effect `com.themikudev.mainfx.filmconvert_nitrate`, catalog id `fx-filmconvert-nitrate`, category FilmConvert. Clean-room 1:1 remake of the FilmConvert **Nitrate** film-look plug-in, built only from the public research entry in `D:/fx/research/parts/vendor_filmconvert.md` (official product page https://www.filmconvert.com/nitrate and its FAQ). Output is `rgba8`, same dimensions, premultiplied RGBA (source alpha is preserved).

**Research honesty.** FilmConvert publishes no parameter reference, defaults, ranges, stock profiles, camera-pack data or algorithms for Nitrate. The research document records only these capabilities: camera pack / picture profile selection (camera make, model, profile), film stock selection (gallery captions name KD P400 Ptra, FJ 8553 ET and KD TMx 100), modeled grain with a grain response curve for highlights / midtones / shadows plus softness and saturation, "Authentic Halation" that traces bright light for a red-channel halo, per-stock custom curves (highlight/shadow roll-offs and individual channels), a full LOG image-processing pipeline, and LUT export. Every formula, stock coefficient, default, range and preset below is therefore a clean-room NinoCut definition, not FilmConvert's proprietary data. LUT export is a host/application feature and is not part of this image effect.

## Pipeline (explicit NinoCut formulas)

All color work is done on straight (unpremultiplied) RGB; alpha is untouched.

1. **Decode (`camera_profile`) — full LOG pipeline.** Source RGB is decoded to scene-linear with the selected input transfer:
   - **Rec.709** (default): `v < 0.081 ? v/4.5 : ((v + 0.099)/1.099)^(1/0.45)`.
   - **Log (Flat)**: generic Cineon-like log decode `0.18 * 2^((v - 0.5) * 6.643856)` (18% scene-linear gray at code 0.5, white near code 0.87).
   - **HLG** (ARIB STD-B67 inverse OETF): `v <= 0.5 ? v^2/3 : (exp((v - 0.55991073)/0.17883277) + 0.28466892)/12`.
   - **PQ** (SMPTE ST 2084 EOTF): `((max(v^(1/78.84375) - 0.8359375, 0)) / (18.8515625 - 18.6875*v^(1/78.84375)))^(1/0.1593017578125)`, scaled by 50 so ~203-nit HDR reference white lands near scene-linear 1.0.
2. **Exposure and channel balance.** Linear gain `2^exposure` (clamped -3..+3 stops), then stock channel gains × user channel trims (`channel_red/green/blue`, 0.5..1.5).
3. **Film stock emulation (`stock`).**
   | Stock | Gain R | Gain G | Gain B | Gamma | Sat base | Grain base | Halation base |
   | --- | --- | --- | --- | --- | --- | --- | --- |
   | KD P400 Ptra (default) | 1.04 | 1.00 | 0.93 | 0.96 | 1.00 | 1.00 | 0.55 |
   | FJ 8553 ET | 0.96 | 1.00 | 1.09 | 1.08 | 1.06 | 0.78 | 0.75 |
   | KD TMx 100 | 1.00 | 1.00 | 1.00 | 1.12 | 1.00 | 0.55 | 0.30 |
   KD TMx 100 is monochrome: after channel gains it converts to `0.30 R + 0.59 G + 0.11 B`. Each channel is then raised to the stock gamma.
4. **Custom curves.** Shadow toe with `sh = shadow_rolloff`: `tk = 0.02 + 0.28*sh`; if `v < tk` then `v = tk * (v/tk)^(1 + 1.5*sh)` (v <= 0 stays 0). Highlight shoulder with `hl = highlight_rolloff`: `knee = clamp(0.95 - 0.6*hl, 0.1, 0.98)`; if `v > knee` then `v = knee + (1 - knee) * (1 - exp(-(v - knee)/(1 - knee)))`. Defaults 0.5 / 0.35. Both are exact identity at roll-off 0 (except the negligible 0.95/0.02 knee points).
5. **Saturation** around Rec.709 luma (0.2126, 0.7152, 0.0722): `mix(luma, c, clamp(stock_sat * saturation, 0, 4))`.
6. **Output encode.** Rec.709 OETF: `v < 0.018 ? 4.5*v : 1.099*v^0.45 - 0.099`, clamped 0..1. Output is always display-encoded Rec.709 regardless of input profile.
7. **Authentic Halation (approximation).** A scalar energy buffer is built from the decoded + exposed scene-linear source highlights: `lum = 0.2126 R + 0.7152 G + 0.0722 B`, `excess = clamp((lum - threshold)/max(1 - threshold, 0.001), 0, 4)`, `energy = excess^2`. It is blurred by a separable 3-tap kernel (0.25, 0.5, 0.25) at offsets -0.85r, 0, +0.85r in two passes (clamp wrap, bilinear), then screened onto the encoded RGB as tint × energy × halation_amount × stock halation base: `out = 1 - (1 - out) * (1 - clamp(tint * energy * strength, 0, 1))`. Default tint #ff5a36, amount 1.0, radius 3 px, threshold 0.7. This reproduces the documented red-orange halo around bright practical lights; FilmConvert's proprietary light-tracing method is not published.
8. **Modeled grain.** Deterministic hash value noise on a `grain_size` px cell grid (default 1.4 px), animated by adding the frame index to the seed; `grain_seed` (0..99) picks a variation. Each noise value is in -1..1 from `hash3(...) * 2 - 1` at four cell corners, bilinearly interpolated (`grain_softness` 0 = crisp cell hash, 1 = fully interpolated). A shared mono noise and three per-channel noises (separate seeds) are mixed by `grain_saturation` (0 = monochrome, 1 = full RGB). Grain is evaluated per channel against that channel's value: shadow weight `1 - smoothstep(0, 0.45, c)`, highlight weight `smoothstep(0.55, 1.0, c)`, midtone weight `1 - shadow - highlight`, combined with `grain_shadows/midtones/highlights` (defaults 0.6 / 1.0 / 1.25). Amplitude is `grain_amount * stock grain base * 0.085 * tone_weight`, added in encoded space and clamped. Higher stock grain bases and the highlight weight mimic the documented per-color, per-exposure grain modeling.
9. **Blend With Original.** `k = blend_with_original / 100`; final premultiplied channels `mix(processed_straight * alpha, source_premultiplied, k)`, clamped to `[0, alpha]`; output alpha equals source alpha. Transparent pixels (alpha 0) remain 0 and all effects scale with alpha on output.

## Parameters

````text
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| camera_profile | enum | "Rec.709" | Rec.709, Log (Flat), HLG, PQ | Input picture profile / camera-pack transfer curve used to decode the source to scene-linear before the film pipeline: Rec.709 (piecewise OETF inverse), Log (Flat) (generic Cineon-like log curve, 18% gray at code 0.5), HLG (ARIB STD-B67 inverse OETF), PQ (SMPTE ST 2084 EOTF scaled so ~203-nit HDR reference white maps near 1.0). Output is always Rec.709-encoded. |
| stock | enum | "KD P400 Ptra" | KD P400 Ptra, FJ 8553 ET, KD TMx 100 | Clean-room film stock emulation selected from stocks named in the vendor gallery captions: KD P400 Ptra (warm color negative, base gains R 1.04 / G 1.00 / B 0.93, gamma 0.96, grain base 1.0, halation base 0.55), FJ 8553 ET (cooler higher-contrast cinema negative, R 0.96 / G 1.00 / B 1.09, gamma 1.08, saturation 1.06, grain 0.78, halation 0.75), KD TMx 100 (black-and-white, luminance weights 0.30/0.59/0.11, gamma 1.12, grain 0.55, halation 0.30). |
| exposure | float | 0 | -3..3 (stops) | Exposure trim in stops (linear gain 2^exposure) applied after input-profile decode and before the stock curve; also shifts halation highlight detection. |
| saturation | float | 1 | 0..2 (x) | Saturation multiplier around Rec.709 luminance after the stock curve; multiplied by the stock base saturation (1.06 for FJ 8553 ET, 1.0 otherwise). |
| highlight_rolloff | float | 0.5 | 0..1 | Custom highlight shoulder strength. Knee = clamp(0.95 - 0.6*rolloff, 0.1, 0.98); above the knee values compress exponentially toward 1.0 (greater roll-off starts earlier and softens whites more). |
| shadow_rolloff | float | 0.35 | 0..1 | Custom shadow toe strength. Toe end tk = 0.02 + 0.28*rolloff; below tk the channel is shaped as tk*(v/tk)^(1 + 1.5*rolloff), darkening and compressing deep shadows while leaving 0 and values >= tk unchanged. |
| channel_red | float | 1 | 0.5..1.5 (x) | Per-channel red gain (individual channel adjustment) applied before the stock gamma/curves. |
| channel_green | float | 1 | 0.5..1.5 (x) | Per-channel green gain applied before the stock gamma/curves. |
| channel_blue | float | 1 | 0.5..1.5 (x) | Per-channel blue gain applied before the stock gamma/curves. |
| halation_amount | float | 1 | 0..3 (x) | Multiplier on the stock halation base strength (0 disables halation). Halation energy = square of the scene-linear highlight excess over the threshold, blurred and screened back with Halation Tint. |
| halation_radius | float | 3 | 0.5..16 (px) | Spread of the halation halo in pixels. The scalar energy buffer is blurred by a separable 3-tap kernel (weights 0.25, 0.5, 0.25) at offsets -0.85*radius, 0, +0.85*radius (approximate Gaussian sigma = 0.6*radius). |
| halation_threshold | float | 0.7 | 0..1 | Scene-linear luminance threshold (Rec.709 luma weights) above which light generates halation; excess is normalized by (1 - threshold) and capped at 4 before squaring. |
| halation_tint | color | "#ff5a36" | color | Color multiplied into the blurred halation energy before the screen composite; default warm red-orange (#ff5a36). |
| grain_amount | float | 1 | 0..3 (x) | Overall grain amount multiplier on the stock grain base (amplitude 0.085 * amount * stock base at tonal weight 1.0); 0 disables grain. |
| grain_size | float | 1.4 | 0.5..4 (px) | Grain cell size in pixels (deterministic hash value-noise grid). |
| grain_softness | float | 0.25 | 0..1 | 0 = crisp blocky grain cells (single hash per cell), 1 = fully bilinear-interpolated soft grain; intermediate values mix both. |
| grain_saturation | float | 0.45 | 0..1 | 0 = monochrome grain shared by all channels, 1 = independent per-channel RGB grain; intermediate values mix mono and per-channel noise with separate seeds. |
| grain_shadows | float | 0.6 | 0..2 (x) | Grain response weight in shadows (weight = 1 - smoothstep(0.0, 0.45, channel_value)); evaluated per channel. |
| grain_midtones | float | 1 | 0..2 (x) | Grain response weight in midtones (weight = 1 - shadow_weight - highlight_weight); evaluated per channel. |
| grain_highlights | float | 1.25 | 0..2 (x) | Grain response weight in highlights (weight = smoothstep(0.55, 1.0, channel_value)); evaluated per channel. |
| grain_seed | int | 0 | 0..99 | Selects one of 100 grain pattern variations; combined with the frame index so grain reseeds deterministically every frame. |
| blend_with_original | float | 0 | 0..100 (percent) | 0 = full Nitrate film look, 100 = original source; mixes premultiplied output back toward the source. |
````

## Presets

- **KD P400 Ptra**: warm color-negative portrait stock at defaults.
- **FJ 8553 ET**: cooler, higher-contrast cinema negative with richer saturation, finer grain and stronger halation.
- **KD TMx 100**: black-and-white fine-grain stock with firmer contrast and subtle halation.
- **Log Flat**: KD P400 Ptra applied to flat log-encoded footage via the Log (Flat) decode profile.
- **Lamp Halation**: stronger, wider red-orange halation with softer highlights and heavier grain.
- **Clean Scan**: grain-free, halation-free film color response.

## Alpha and limitations

- Alpha is preserved exactly; transparent pixels stay transparent (premultiplied 0) and semi-transparent pixels receive the grade and grain scaled by their alpha. Halation energy is derived from straight source color, so a transparent layer still keeps its own halo inside its own alpha silhouette rather than bleeding into neighbors.
- Clean-room approximations: camera packs are reduced to four input transfer profiles; film stocks are three analytic coefficient sets; halation uses an isotropic separable 3-tap blur (a single red-orange halo width) instead of proprietary light tracing; grain is hash value noise rather than scanned grain plates. No LUT export, camera-specific sensor matching, or multi-frame motion blur (not documented / not applicable to a single-frame effect).
- Defaults, ranges and presets are NinoCut choices because the vendor publishes none.
- Fuel: 3 intermediate `rgba32f` passes + final shader (4 <= 8). Halation pass structure costs only ~7 pass taps per pixel (scalar 3-tap H + 3-tap V + 1 read), plus closed-form math for decode/curves/hash grain — well inside the 200M/frame budget and the <= ~17-25 bilinear taps/pixel guideline.
