# BCC+ Color Spot

NinoCut MainFX effect `com.themikudev.mainfx.bcc_color_spot` — clean-room v3 implementation of **BCC+ Color Spot** (Boris FX Continuum 2027, category *BCC Grads and Tints*).

Tints an image with presets modeled on common photographic filters while leaving an adjustable central/positioned elliptical spot at its normal color. Position, aspect, radius, blurred falloff and inversion are controllable; Preserve Highlights, Exposure Compensation, Mix with Original and a Spot diagnostic matte are included. Built only from public documentation; no vendor code or filter presets were used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Output / Spot) | `view`: Output shows the filtered image with the protected spot unchanged; Spot shows the effective protected-spot matte (white = untouched spot, black = filtered surround), premultiplied by source alpha. |
| Color | `color` (default warm #e3a35c): photographic filter colour multiplied with straight source RGB outside the spot. |
| Opacity | `opacity` 0..100% (default 70): strength of the colour filter outside the protected spot. |
| Preserve Highlights | `preserve_highlights` 0..100%: reduces filter weight smoothly on bright pixels over Rec.709 luma 0.5..1.0. |
| Exposure Compensation | `exposure_compensation` -4..4 stops: gain 2^stops on the filtered colour to add back brightness lost through the filter. |
| Position / Position X / Position Y | `position_x`, `position_y` 0..1 (default 0.5, 0.5): spot centre on the layer (the on-screen Position handle is split into X and Y parameters in NinoCut). |
| Aspect | `aspect` 0.1..10: divides horizontal spot distance; >1 widens the spot horizontally, <1 makes it taller. |
| Radius | `radius` 0..300% (default 35%): un-blurred protected spot radius as a percentage of the frame half-diagonal. |
| Falloff Radius | `falloff_radius` 0..200% (default 35%): width of the blurred edge as a percentage of the half-diagonal. |
| Falloff | `falloff` 0..100% (default 50%): moves the blurred transition toward the spot center. |
| Invert | `invert` bool: flips the protected-spot matte so the center is filtered and the surround stays at normal color. |
| Mix with Original | `mix_with_original` 0..100%: 0 = full filter, 100 = original. |
| GPU Rendering | `gpu_rendering`: compatibility menu (Default, 16 Bit Float, 32 Bit Float, Disabled); NinoCut computes in f32, so output is identical. |

The docs report 15 documented controls/notes including the on-screen Position handle as a separate row; here Position is represented by `position_x` and `position_y` (14 parameters total). Boris FX does not publish numeric defaults, ranges, filter transmission curves, falloff shape or preset names. Defaults, bounds, presets and formulas below are clean-room choices. Mocha/Pixel Chooser masking, Compare Mode, FX Editor preset management and host colour management are omitted.

## Formulas (clean-room)

1. **Spot geometry.** `cx = position_x * (W-1)`, `cy = position_y * (H-1)`; `dx = (x - cx)/aspect`, `dy = y - cy`; `half = 0.5 * hypot(W, H)`; normalized distance `d = hypot(dx, dy)/half`.
   With `R = radius/100`, `FR = falloff_radius/100`, `f = falloff/100`:
   `inner = R - f*FR`, `outer = R + (1-f)*FR`.
   If `outer - inner > 1e-6`: `spot0 = 1 - smoothstep(inner, outer, d)`; otherwise hard edge `spot0 = (d <= inner) ? 1 : 0`. Then `spot = invert ? 1 - spot0 : spot0`. The protected spot is where `spot` is 1; filter coverage is `1 - spot`.
   - At defaults (R=0.35, FR=0.35, f=0.5): inner = 0.175, outer = 0.525 half-diagonals, a symmetric soft edge centered at 35%.
   - Falloff 0% puts the transition entirely outside Radius; Falloff 100% puts it entirely inside Radius.
2. **Filtered colour (straight RGB).** Unpremultiply source when alpha > 1e-6, clamp 0..1. Filter gain `ev = 2^exposure_compensation`; filtered channel = `clamp(src * color * ev, 0, 1)` — a multiplicative photographic colour-filter (gel absorption) model.
3. **Highlight protection and weight.** Rec.709 luma `Y = 0.2126R + 0.7152G + 0.0722B`; `hp = 1 - (preserve_highlights/100) * smoothstep(0.5, 1.0, Y)`. Effective filter weight outside the spot:
   `w = (1 - spot) * (opacity/100) * hp * (1 - mix_with_original/100)`.
4. **Output.** Straight result `out = clamp(mix(src, filtered, w), 0, 1)`; RGB is re-premultiplied by unchanged source alpha; output alpha = source alpha.
5. **Spot view.** RGB = `spot * source alpha` in all three channels (grayscale matte), alpha = source alpha. Mix with Original, Opacity, Color and Highlight protection do not change the Spot matte; Invert does (the matte is the effective protected spot).

## Alpha, colour and early-outs

Input/output are premultiplied RGBA8; RGB is unpremultiplied when alpha > 1e-6, clamped, processed straight and re-premultiplied by unchanged source alpha. Transparent pixels stay transparent. Colour components are clamped 0..1; any alpha in the colour chip is ignored.

Early-outs: in Output view, source alpha <= 1e-6 returns transparent source; opacity <= 0 returns source; mix_with_original >= 99.999 returns source; and a pure white filter with zero stops (`color = (1,1,1)` and `2^EV = 1`) returns source because the filtered colour equals the source everywhere. Spot view still computes geometry (needed for the diagnostic matte). Geometry is skipped only through these early-outs in Output; there are no loops or taps.

## Caps, approximations and fuel

- **Single shader, O(1) per pixel**: one smoothstep ellipse evaluation, no loops, no texture taps, no passes. Fuel is tiny and constant per pixel (far below the 2e9 host cap at any supported dimension).
- **Approximations**: the vendor's exact photographic-filter response, default colour, spot falloff curve, radius units and presets are unpublished. This clean-room version uses multiplicative RGB filtering, stops-based exposure compensation, a smoothstep ellipse with a split inner/outer falloff, a sine-free Rec.709 highlight-protection ramp (0.5..1.0 luma), and a half-diagonal radius normalization. Position is split into separate X/Y parameters because NinoCut v3 has no interactive on-screen handle. Invert flips the protected spot matte and therefore flips which region receives the filter. "Spot" view shows the protected matte (like the color-spot shape in the output), not the filtered image. GPU Rendering is metadata only.
- **Alpha note**: alpha is always preserved from source. There is no Unmultiply/Preserve Alpha toggle in the documented controls list.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Spot | Effect Controls | Output composite or protected-spot matte diagnostic. |
| color | color | #e3a35c | colour | Effect Controls | Photographic filter colour outside the spot. |
| opacity | float | 70 | 0..100 % | Effect Controls | Filter strength outside the protected spot. |
| preserve_highlights | float | 40 | 0..100 % | Effect Controls | Smoothstep highlight protection over Rec.709 luma 0.5..1.0. |
| exposure_compensation | float | 0 | -4..4 stops | Effect Controls | Gain 2^stops on the filtered colour. |
| position_x | float | 0.5 | 0..1 | Spot | Horizontal spot centre (0 = left edge, 1 = right edge). |
| position_y | float | 0.5 | 0..1 | Spot | Vertical spot centre (0 = top edge, 1 = bottom edge). |
| aspect | float | 1 | 0.1..10 x | Spot | Ellipse aspect: >1 widens horizontally, <1 makes taller. |
| radius | float | 35 | 0..300 % | Spot | Un-blurred protected-spot radius (% of frame half-diagonal). |
| falloff_radius | float | 35 | 0..200 % | Spot | Blurred falloff width (% of half-diagonal). |
| falloff | float | 50 | 0..100 % | Spot | Moves blur toward center: inner = R - f·FR, outer = R + (1-f)·FR. |
| invert | bool | false | true/false | Spot | Flips the spot so the center receives filter and outside stays normal. |
| mix_with_original | float | 0 | 0..100 % | Spot | 0 = filtered, 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Spot | Compatibility-only control; no visual effect. |

Inputs: none. Output: RGBA8 at source dimensions.

## Presets

| Preset | Description |
| --- | --- |
| warming_spot | Warm 85-style photographic filter outside a soft central spot, +0.25 stops, 75% opacity. |
| cooling_spot | Cool blue filter with stronger highlight protection and +0.3 stops. |
| red_enhancer | Red enhancer-style filter leaving a compact central spot. |
| tobacco_spot | Sepia/tobacco warming filter around a larger soft spot. |
| inverted_spot | Cool blue filter inside the spot; surrounding frame stays at normal color. |
| tall_spot | Portrait-elliptical spot (aspect 0.55) with a green-teal filter and inward-shifted falloff. |
| spot_preview | Diagnostic Spot view of the protected-spot matte for positioning/sizing. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_color_spot' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_color_spot' --out 'D:/fx/ninocut-fx-test/wave20/bcc_color_spot/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-color-spot/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
