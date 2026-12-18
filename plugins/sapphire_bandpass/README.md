# BandPass

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_bandpass` (catalog `fx-sapphire-bandpass`). A clean-room remake of Boris FX Sapphire 2027 `S_BandPass` (Other Stylize) built only from public documentation (`https://borisfx.com/documentation/sapphire/ae/bandpass/` and the shared Sapphire technical notes); no Sapphire source code was used. Output is `rgba8`, same dimensions, premultiplied RGBA.

Generates an X-ray-like look with a band-pass filter: two blurs of different widths are computed, their difference is scaled by Brightness, adjusted by Saturation, and offset by Offset Darks, leaving only the middle band of frequencies. Frequencies above and below the cutoffs are attenuated.

## Clean-room notes (documented behavior vs. chosen formulas)

Boris FX documents the inputs, controls, defaults and qualitative behavior of S_BandPass, but not its internal equations. The following are honest clean-room choices:

- **Blur width convention:** `Blur Amount` is treated as a normalized Gaussian sigma: `sigma_x = max(BlurAmount, 0) * max(BlurRel.x, 0) * D`, `sigma_y = max(BlurAmount, 0) * max(BlurRel.y, 0) * D`, with reference size `D = max(width, height)` pixels. `Blur Rel X = 0` therefore disables horizontal blur (vertical-only blur); `Blur Rel Y = 0` disables vertical blur (horizontal-only blur).
- **Kernel:** separable 5-tap Gaussian approximation with normalized weights `exp(-0.5 k^2)` for `k = -2..2` and tap offsets `k * 1.04012 * sigma` (the constant makes the discrete kernel standard deviation equal to sigma; maximum tap offset is about 2.08 sigma). Taps use bilinear filtering with clamped edges; large blur amounts are not iterated or widened beyond these 5 fixed taps.
- **Band-pass order:** the result is `Blur1 - Blur2` (Blur Amount1 is the first/smaller blur by default). Swapping the two amounts inverts the sign of the band. For an opaque image the filter passes the band between the two blur cutoffs and outputs a flat Offset Darks gray where both blurs agree.
- **Difference formula:** `diff = C1 - C2`; `x = diff * Brightness`; `luma = 0.2126*x.r + 0.7152*x.g + 0.0722*x.b`; `y = luma + Saturation * (x - luma) + Offset Darks`; output clamped to 0..1 (RGBA8). Saturation and Offset Darks commute; Brightness also commutes with Saturation. Negative Brightness or Saturation is allowed ("range any"). `Offset Darks` is a constant gray offset (negative deepens darks).
- **Documented range "any":** `brightness`, `saturation` and `offset_darks` declare no min/max; `blur_amount1`, `blur_amount2` and `blur_mask` declare min 0 without a max (negative values are clamped at 0 in the shader).
- **Host-only controls:** `show_blur_amount1` and `show_blur_amount2` are AE/Premiere on-screen widget toggles documented on the effect; NinoCut has no screen widgets, so they are accepted as no-ops. The 15 shared Sapphire controls (Load/Save Preset, Mocha mask/tracking suite, Combine Masks, etc.) are host UI features and are not implemented. As a clean-room stand-in for the Mask input, this plugin provides the optional `mask` image input with Mask Use, Blur Mask and Invert Mask.
- **Not reproduced:** Sapphire's exact Gaussian implementation, its resolution scaling of Blur Amount, motion blur, OCIO color management, pixel aspect ratio handling and GPU path are not available in v3 and may differ from the proprietary plug-in.

## Inputs

- **Source** (implicit, required): the layer to process, RGBA8 premultiplied.
- **`mask`** (role `matte`, optional, supplied with `--effect-input mask=<image>`): interpolates between the result and the Source input. White mask areas use the effect result, black areas use the Source clip. Mask Use selects the monochrome value: `Luma` = `0.2126 R + 0.7152 G + 0.0722 B` on the mask's stored RGB channels; `Alpha` = the mask alpha channel. Blur Mask blurs that scalar with the same 5-tap Gaussian kernel using sigma `max(BlurMask, 0) * max(W, H)` (isotropic), then Invert Mask optionally computes `1 - mask`.
- **`enable_mask` (Use Mask)** is a NinoCut-only switch, default off (= Mask None) because absent optional inputs sample as 0 and the v3 DSL cannot test whether an input was supplied. Turn it on after supplying `mask`. With Use Mask on but no `mask` supplied the mask reads 0 (black) and the output equals the source baseline.

## Formula (explicit NinoCut definition, pixel centers at integer coordinates, y down)

**Passes `bp_b1h`, `bp_b1v` (rgba32f):** horizontal then vertical 5-tap normalized Gaussian with `sigma = max(BlurAmount1, 0) * max(BlurRel.x|y, 0) * max(W, H)` over the source's stored premultiplied RGBA. Result `B1 = (B1.r, B1.g, B1.b, B1.a)`. When sigma < 0.0001 the pass is an exact identity.

**Passes `bp_b2h`, `bp_b2v` (rgba32f):** the same two separable passes with Blur Amount2, giving `B2`.

**Passes `bp_mh`, `bp_mv` (rgba32f):** the selected mask scalar (luma or alpha) blurred horizontally then vertically with `sigma = max(BlurMask, 0) * max(W, H)`, giving `M` in [0,1]. These passes output 0 without sampling when Use Mask is off.

**Final shader:**

1. Opacity mode handling of blurred colors:
   - **Normal (default):** the source is treated as straight (non-premultiplied) like AE input. Blurred straight color `C_i = clamp(B_i.rgb / B_i.a, 0, 1)` when `B_i.a > 1e-6`, else 0. (This equals blur(premultiplied RGB) / blur(alpha).)
   - **All Opaque:** input is treated as fully opaque; `C_i = B_i.rgb` (stored RGB used directly, alpha ignored).
   - **As Premult:** input is treated as already premultiplied; `C_i = B_i.rgb` (stored RGB filtered directly).
2. Band difference, color scaling and offset: `diff = C1 - C2`; `x = diff * Brightness`; `luma = 0.2126 x.r + 0.7152 x.g + 0.0722 x.b`; `e = luma + Saturation * (x - luma) + Offset Darks`.
3. Result in premultiplied output:
   - **Normal:** `result.rgb = clamp(e, 0, 1) * source.alpha`.
   - **All Opaque:** `result.rgb = clamp(e, 0, 1)`.
   - **As Premult:** `result.rgb = clamp(e, 0, source.alpha)` (keeps RGBA premultiplied; the offset is therefore limited by alpha, matching the documented "results will also be in premultiplied form, which is sometimes less correct").
4. Mask blend: with Use Mask off, final RGB = `result.rgb`. With Use Mask on, `m = InvertMask ? 1 - M : M` and `final.rgb = mix(base.rgb, result.rgb, m)`, where `base` is the original premultiplied source for Normal/As Premult and the straight opaque source (`source.rgb / source.alpha`, or 0 at alpha 0) for All Opaque.
5. Alpha: BandPass copies alpha unchanged from the first input; Normal and As Premult output `source.alpha`, All Opaque outputs 1. Mask blending does not change alpha.

## Defaults and NinoCut choices

Documented defaults: Blur Amount1 0.112, Blur Amount2 0.224, Blur Rel [1 1], Brightness 3, Saturation 1, Offset Darks 0.5, Opacity Normal, Mask Use Luma, Blur Mask 0.05, Invert Mask off, Show Blur Amount1/2 on. NinoCut additions: `enable_mask` (Use Mask) default off. Blur normalization (relative to `max(W, H)`, 5-tap truncated Gaussian, tap scale 1.04012) and the `Blur1 - Blur2` order are clean-room definitions because the public docs list no equations.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_amount1 | float | 0.112 | 0..undefined (x reference size) | Width of the first Gaussian blur (normalized sigma as a fraction of max(layer width, layer height), scaled by Blur Rel X/Y). Documented default 0.112, range 0 or greater; negative values are treated as 0. The band-pass result is Blur1 - Blur2 (first blur minus second blur); together the two blur widths set the lower and upper band edges. |
| blur_amount2 | float | 0.224 | 0..undefined (x reference size) | Width of the second Gaussian blur (normalized sigma as a fraction of max(layer width, layer height), scaled by Blur Rel X/Y). Documented default 0.224, range 0 or greater; negative values are treated as 0. With equal blur amounts the difference is zero and the output is flat Offset Darks gray. |
| blur_rel | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Relative horizontal (X) and vertical (Y) blur widths, default [1 1], components expected 0 or greater (negative components are treated as 0). X = 0 gives a vertical-only blur (no horizontal blur); Y = 0 gives a horizontal-only blur. Applied to both source blurs. |
| brightness | float | 3 | undefined..undefined (x) | Scales the brightness of the band-pass difference: diff * Brightness. Documented default 3, range any. Applied before Saturation and Offset Darks. |
| saturation | float | 1 | undefined..undefined (x) | Scales color saturation around Rec.709 luma (0.2126 R + 0.7152 G + 0.0722 B): out = luma + Saturation * (c - luma). Documented default 1, range any; 0 gives monochrome, values above 1 intensify color, negative values invert chroma. |
| offset_darks | float | 0.5 | undefined..undefined (gray) | Constant gray value added to all three channels of the scaled/saturated result: out = sat(diff * Brightness) + Offset Darks. Documented default 0.5, range any; negative values deepen darks and increase contrast; output is clamped to 0..1. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/transparency handling. Normal: recover straight color as blur(P)/blur(alpha), filter straight color, re-premultiply by source alpha. All Opaque: ignore alpha, treat stored RGB as opaque colors, output alpha 1. As Premult: treat stored RGB as already premultiplied, filter them directly, and clamp the result to source alpha. |
| enable_mask | bool | false | bool | NinoCut extension switch (default off = Mask None). Absent optional inputs sample as 0 and the v3 DSL has no input-presence query, so turn this on when supplying the mask input; when on, the mask interpolates between the Source clip (black) and the effect result (white). If on with no mask supplied, the mask reads black and the output equals the source baseline. |
| mask_use | enum | "Luma" | Luma, Alpha | How the mask input is reduced to a monochrome mask. Luma: 0.2126 R + 0.7152 G + 0.0722 B on the stored RGB channels. Alpha: only the alpha channel. |
| blur_mask | float | 0.05 | 0..undefined (x reference size) | Gaussian blur width (normalized sigma against max(W,H), same 5-tap kernel) applied to the selected monochrome mask before use. Documented default 0.05, range 0 or greater. No effect unless Use Mask is on. |
| invert_mask | bool | false | bool | Invert the (blurred) mask before blending, so the effect is applied where the mask is black instead of white. No effect unless Use Mask is on. |
| show_blur_amount1 | bool | true | bool | Documented AE/Premiere on-screen widget visibility toggle. NinoCut has no on-screen widgets; accepted for parameter-table parity and has no image effect. |
| show_blur_amount2 | bool | true | bool | Documented AE/Premiere on-screen widget visibility toggle. NinoCut has no on-screen widgets; accepted for parameter-table parity and has no image effect. |

## Presets

- **default**: Documented default settings: Blur Amount1 0.112, Blur Amount2 0.224, Blur Rel [1 1], Brightness 3, Saturation 1, Offset Darks 0.5, Normal opacity, Luma mask use, Blur Mask 0.05, mask off.
- **xray_soft**: Soft X-ray look: wider blur band (0.05 / 0.16), moderate brightness 3.2, low saturation 0.35 and slightly lowered offset 0.42.
- **neon_edges**: Tight, vivid edge halos: blur band 0.02 / 0.10, brightness 4.5, saturation 1.6, offset 0.5.
- **fine_detail**: Fine high-frequency band for subtle texture and thin lines: blur band 0.008 / 0.035, brightness 2.6, saturation 0.9.
- **mono_xray**: Monochrome X-ray: blur band 0.08 / 0.2, brightness 3, saturation 0, lifted offset 0.55.
- **horizontal_scan**: Horizontal-only blur band (Blur Rel [1 0]) for vertical edge emphasis: blur band 0.02 / 0.10, brightness 3, saturation 1.2.
- **masked_luma**: Default band-pass gated by the mask input Luma (supply --effect-input mask=<image>); Blur Mask 0.05, not inverted.
- **masked_alpha_inverted**: Default band-pass gated by the inverted, blurred mask alpha (supply --effect-input mask=<image>): Mask Use Alpha, Blur Mask 0.1, Invert Mask on.

## Limits, caps and edge cases

- **Output:** `rgba8` only, same dimensions as the source; values are clamped to 0..1 and quantized to 8 bits per channel.
- **Fixed bounded work:** 6 blur passes plus the final shader (7 passes total, limit 8). Every blur loop runs exactly 5 iterations (k = -2..2) or is skipped when sigma < 0.0001; cost is independent of Blur Amount. Per pixel: 80 bilinear taps (source blur passes) with Use Mask off; +10 bilinear taps for Mask Use Alpha or +20 for Mask Use Luma (mask blur passes, Luma samples R, G and B per tap). The final shader reads 8 stored pass values plus 1 mask value; the source pixel is the built-in channel input. No image-sized loops, no buffers.
- **Large blur amounts:** widths are normalized to the layer, so a value of 1.0 is a sigma of one full layer dimension; the 5 fixed taps become very sparse and may show faint banding on fine detail. Values >= 0 are accepted.
- **Blur Rel:** negative components are treated as 0. X = 0 yields vertical-only blur; Y = 0 yields horizontal-only blur; both 0 makes both blurs identities (diff 0, flat Offset Darks gray).
- **Alpha:** Normal and As Premult copy source alpha; All Opaque outputs alpha 1. At alpha 0 the Normal result RGB is 0. As Premult processes stored RGB without unpremultiplying and clamps to source alpha.
- **Mask:** without Use Mask the mask input is ignored. With Use Mask on and no mask supplied, the mask samples 0 (black) so the source baseline is returned. Mask Luma uses stored RGB channels (premultiplied mask RGB as stored).
- **Approximation status:** clean-room from public docs only; NOT byte-identical to Boris FX Sapphire 2027 S_BandPass.
