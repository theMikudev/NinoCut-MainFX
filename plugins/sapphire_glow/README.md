# Glow

Clean-room NinoCut MainFX v3 remake of the Boris FX Sapphire 2027 **Glow** effect (catalog id `fx-sapphire-glow`, Sapphire category Glow Effects, plug-in identifier `S_Glow`). It is built only from the public research documentation in `third_sapphire.md` / `sapphire_parsed.json` (Boris FX Sapphire 2027 pages for Glow and General User Info). No Sapphire code was copied; the internal math below is an original clean-room implementation where the official docs list only controls and behavior.

## Behavior

Flash a thresholded copy of the Source, blur it with a separable color-dependent Gaussian glow, scale it by Brightness and Color, optionally modulate it with dusty atmosphere noise, and combine it with the Source/Background image. Width, Width X/Y and Width Red/Green/Blue control horizontal/vertical and per-channel falloff; Subpixel keeps widths smooth for animation. Optional inputs: Background (combine target; defaults to Source) and Matte (monochrome mask or color matte scaling source glow colors before the glow is generated). A Threshold diagnostic Show mode exposes the thresholded glow source.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 2 | 0..8 (x) | Scales the brightness of all glows. |
| color | color | "#ffffff" | color | Scales the color of the glows (RGB multiplier). |
| threshold | float | 0.5 | 0..4 (level) | Glows are generated only from source pixels brighter than this value; 0 glows from every non-black area. |
| threshold_add_color | color | "#000000" | color | Raises the threshold on areas containing this color, reducing their glow contribution. |
| glow_width | float | 0.4 | 0..4 (x) | Scales the glow distance; zero still enhances bright areas. |
| width_x | float | 1 | 0..4 (x) | Scales horizontal glow width; 0 leaves vertical glow only. |
| width_y | float | 1 | 0..4 (x) | Scales vertical glow width; 0 leaves horizontal glow only. |
| width_red | float | 1 | 0..4 (x) | Scales red glow width. |
| width_green | float | 1.2 | 0..4 (x) | Scales green glow width. |
| width_blue | float | 1.4 | 0..4 (x) | Scales blue glow width. |
| subpixel | bool | true | bool | Use continuous subpixel glow offsets for smooth animation; when off offsets are rounded to whole pixels. |
| show | enum | "Result" | Result, Threshold | Result shows the combined image; Threshold shows the thresholded glow source. |
| combine | enum | "Screen" | Mult, Add, Screen, Difference, Overlay | How the glow is combined with Source/Background. Ignored when Light Background is 1. |
| edge_mode | enum | "Reflect" | Reflect, Transparent | Reflect mirrors outside-frame samples; Transparent treats outside samples as zero. |
| affect_alpha | float | 1 | 0..4 (x) | Adds glow opacity to output alpha from the maximum RGB glow brightness. |
| glow_from_alpha | float | 0 | 0..1 | 0 uses RGB, 1 generates grayscale glow from source alpha; intermediate values interpolate. |
| glow_under_source | float | 0 | 0..1 | Composites Source over the glow/background instead of combining glow on top. |
| light_background | float | 0 | 0..1 | Makes the glow appear to cast light onto the background; at 1 Combine is ignored. |
| source_opacity | float | 1 | 0..1 | Scales Source opacity when compositing; does not affect glow generation. |
| bg_brightness | float | 1 | 0..4 (x) | Scales Background brightness when a Background input is provided. |
| invert_matte | bool | false | bool | Inverts the supplied Matte input; no effect when no Matte is present. |
| expand_borders | bool | false | bool | Approximates transparent padding beyond the frame by treating outside samples as transparent; output dimensions stay the same. |
| atmosphere_amp | float | 0 | 0..4 | Amount of dusty atmospheric modulation applied to the glow; 0 is smooth. |
| atmosphere_freq | float | 1 | 0.1..20 | Spatial frequency of atmospheric noise. |
| atmosphere_detail | float | 0.6 | 0..1 | Amount of fine atmospheric detail (1 to 5 fbm octaves). |
| atmosphere_seed | float | 0.123 | 0..1000 | Deterministic seed for atmospheric noise. |
| atmosphere_speed | float | 1 | -10..10 | Evolution speed of atmospheric noise over time; 0 is static. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling: All Opaque ignores input alpha, Normal un-premultiplies for thresholding, As Premult treats input RGB as already premultiplied. |

## Clean-room formulas

- **Sigma (pixels):** let `ref = min(width, height)`. For channel c in R,G,B, `sigma_x = Glow Width * (ref / 8) * Width X * Width_c` and `sigma_y = Glow Width * (ref / 8) * Width Y * Width_c`. With defaults at 64x64 this gives sigma 3.2 / 3.84 / 4.48 px for R/G/B.
- **Three-tap Gaussian quadrature:** each axis is a fixed 3-iteration loop with offsets `-sqrt(3)*sigma, 0, +sqrt(3)*sigma` and weights `1/6, 2/3, 1/6`. Its variance equals `sigma^2`, keeping the separator accurate without long kernels. Subpixel off rounds the offsets to whole pixels. Horizontal then vertical passes produce a separable per-channel glow; this is 18 bilinear pass taps per pixel total (3 channels x 3 taps x 2 axes), plus nearest samples for Matte/Background/current passes.
- **Thresholded source:** evaluation color is straight Source RGB in Normal opacity mode and premultiplied RGB in As Premult / All Opaque modes. Brightness is `max(R,G,B)`. Effective threshold is `Threshold + dot(evalRGB, ThresholdAddColor)`. Glow weight is `clamp((brightness - effectiveThreshold) / max(1 - effectiveThreshold, 0.001), 0, 1)`, preserving source hue while restricting glow to brighter areas. RGB glow source = `premultRGB * matteRGB * weight`.
- **Glow From Alpha:** alpha weight uses the same threshold formula on source alpha (Threshold Add Color contributes its channel average). Its grayscale source is `weightAlpha * luminance(matteRGB)`. RGB and grayscale sources are mixed linearly by Glow From Alpha.
- **Atmosphere:** when Atmosphere Amp > 0, `mod = max(0, 1 + Amp * (2*fbm2(x*freq*8/ref, y*freq*8/ref + time*Speed, Seed*17+3.7, octaves) - 1))`, with `octaves = 1 + floor(Detail*4)` (1..5). Each channel of the scaled glow is multiplied by `mod`.
- **Combine:** Mult = `base * glow`; Add = `base + glow`; Screen = `b + g - b*g`; Difference = `|b - g|`; Overlay = `b < 0.5 ? 2*b*g : 1 - 2*(1-b)*(1-g)` (b and g clamped to 0..1 for Screen/Difference/Overlay). Light Background uses Screen to cast glow onto Background and ignores Combine at 1.
- **Compositing:** source layer is Source RGB/alpha scaled by Source Opacity. If Background is provided, it is multiplied by Bg Brightness and Source is composited over it; otherwise Background falls back to Source. Glow Under Source mixes toward Source-over-(Background combined with glow). Light Background mixes toward Source-over-Screen(Background, glow). Glow opacity is `glowAlpha = clamp(max(R,G,B glow) * Affect Alpha, 0, 1)`.

## Defaults

Matches the documented Sapphire defaults: Brightness 2, Color white, Threshold 0.5, Threshold Add Color black, Glow Width 0.4, Width X/Y 1, Width Red/Green/Blue 1/1.2/1.4, Subpixel on, Show Result, Combine Screen, Edge Mode Reflect, Affect Alpha 1, Glow From Alpha 0, Glow Under Source 0, Light Background 0, Source Opacity 1, Bg Brightness 1, Invert Matte off, Expand Borders off, Atmosphere Amp 0 / Freq 1 / Detail 0.6 / Seed 0.123 / Speed 1, Opacity Normal.

## Alpha and premultiplied I/O

NinoCut images and outputs are premultiplied RGBA. Normal mode un-premultiplies for threshold evaluation and outputs premultiplied RGBA. As Premult thresholds/uses RGB as already premultiplied. All Opaque ignores input alpha and forces output alpha 1. Output alpha combines source/background alpha with `glowAlpha` using an over relation; final RGB is clamped to `[0, outputAlpha]` to preserve valid premultiplied RGBA. Show Threshold outputs the thresholded RGB with alpha 1. Affect Alpha 0 keeps glow RGB but does not add glow alpha (and premult clamping can hide it on fully transparent pixels).

## Caps, approximations and limits

- **Fixed dimensions:** output dimensions always equal the input; borders cannot physically expand. Expand Borders is approximated by forcing transparent (zero) outside-frame sampling, equivalent to transparent padding cropped back to the original frame.
- **Optional input presence:** the SDK has no input-connected query. Background is treated as supplied when its sampled alpha > 1e-5 or RGB sum > 1e-5; otherwise Source is used as Background. Matte is treated as supplied under the same test; otherwise matte factor is white. Fully transparent Background pixels or fully zero-alpha/zero-RGB matte pixels therefore trigger the fallback locally.
- **Matte:** applies to RGB glow generation as a color multiplier and to alpha-generated glow by matte luminance. Invert Matte uses `matteAlpha - matteRGB` (1 - gray for opaque mattes) and has no effect when Matte is absent.
- **Not exposed:** Sapphire host UI-only controls (Load/Save Preset, Mocha/mask tracking suite, Show Glow Width widget), motion blur, OCIO, pixel-aspect override and host preset browser are outside this effect plugin. Numeric ranges are capped for finite UI/manifest validation (for example Atmosphere Speed -10..10, Atmosphere Seed 0..1000).
- **Performance:** 3 render passes + final shader (4 total, limit 8); 18 bilinear blur taps/pixel in fixed 3-iteration loops; atmosphere fbm2 runs only when Atmosphere Amp > 0 and uses at most 5 octaves. Fuel use is bounded and the default plus all presets pass a 64x64 render within the 200M fuel budget.

## Presets

- **classic_screen** — Balanced classic glow screened over the source.
- **soft_bloom** — Wide, cool, gentle bloom.
- **warm_neon** — Warm additive neon glow with slightly tighter green and blue falloff.
- **anamorphic_blue** — Wide horizontal blue streak glow with tight vertical width.
- **glow_under_source** — Glow sits under a semi-transparent source with the background visible.
- **light_background_warm** — Warm glow casts light onto the background through a faded source.
- **dusty_atmosphere** — Broad cream glow shining through animated dusty noise.
- **matte_alpha_glow** — Grayscale glow from inverted matte-gated source alpha.
- **threshold_view** — Diagnostic view of the thresholded glow source.

## CLI example

```pwsh
ninocut render start project.json --output out/glow.png --frame 0 ^
  --effect-plugin com.themikudev.mainfx.sapphire_glow --effect-preset classic_screen ^
  --effect-input background=background.png --effect-input matte=matte.png ^
  --session-id <ID> --json
```
