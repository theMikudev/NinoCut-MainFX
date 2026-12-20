# Chromatic Aberration

NinoCut MainFX effect `com.themikudev.mainfx.universe_chromatic_aberration` — a clean-room remake of Maxon/Red Giant **Universe — Chromatic Aberration** (catalog `fx-rg-universe-chromatic-aberration`, category Distortions), implemented only from public documentation notes in `research/parts/redgiant_u02.md` and optical math. No Red Giant source code, binaries or presets were used.

## Behavior

Chromatic Aberration simulates a lens failing to focus all colors to one convergence point: red, green and blue are sampled at separate radial positions (distortion, scale, rotation), with optional multi-pass softening, edge-weighted blur, color controls and lens-dirt textures.

### Clean-room model

1. **Center** (vec2, default [0.5,0.5]): `cx = center.x*W`, `cy = center.y*H`. Pixel deltas `dx=x-cx`, `dy=y-cy`; normalized radius squared `r2=(dx/(W/2))^2+(dy/(H/2))^2`.
2. **Neutral check**: if Distortion Amount, Scale X/Y, Rotation, per-channel Distortion/Scale and Additional Lens Distortion are all at defaults, the aberration loop is skipped entirely and source channels are used directly.
3. **Radial distortion coefficient**: `kbase = (Distortion Amount/8)*0.22 + (Additional Lens Distortion/100)*0.35`; per channel `k = kbase - channelDistortion*0.2` (negative channel distortion makes k positive, which bulges the center toward the viewer as documented). Radial sampling factor `m = max(1 + k*r2*pm, 0.05)`.
4. **Scale**: `Scale X/Y` (0.1..4, default 1; Uniform Scale links Y to X) and per-channel Red/Green/Blue Scale (0.1..4, default 1). Sampling deltas are divided by global scale and channel scale, so Red Scale 2.0 enlarges red 2x and Green Scale 0.8 contracts green.
5. **Rotation** (-720..720°, default 0): whole-layer rotation with channel-dependent rates: red 1.03x, green 1.0x, blue 0.97x (pinwheel separation). Reverse swaps the red/blue rates and effective red/blue distortion/scale.
6. **Passes** (int 1..30, default 1): the loop averages `passes` taps with pass variation `pm = 1 + (j/(passes-1)-0.5)*0.08` (pm = 1 for one pass) applied to radial factors and channel angles; more passes smooth/blur the color separation as documented.
7. **Sampling**: warped RGB coordinates use `input_*(source, px, py, filter, clamp)` where **Blur Filter** maps None → nearest 0, Cubic → 2, Bilinear → 1. **Process Alpha** off keeps the source alpha; on samples alpha at the green channel's warped coordinate and averages over passes. Reverse swaps effective red/blue distortion and scale parameters.
8. **Flatten** (0..100, default 0): blends red and blue toward the green sample: at 100 channel separation is eliminated.
9. **Gaussian Blur / Radial Blur / Lens Radius / Edge Falloff**: `rN = distance(pixel, center) / (0.5*diag)`, `lensR = Lens Radius / (0.5*diag)`, `edge = smoothstep(lensR, min(lensR + max(EdgeFalloff/100*(1-min(lensR,0.98))+0.02, 0.02), 2), rN)`; zero inside Lens Radius and when lensR >= 1. Gaussian blur is a 5-tap cross (center 0.4, 4 axis taps 0.15 each) with tap radius `Gaussian Blur*0.25*edge` px (max 25 px). Radial blur is a 3-tap directional blur (0.25, 0.5, 0.25) along the center-to-pixel radial direction with radius `Radial Blur*0.5*edge` px (max 50 px). When both are active they are mixed by their slider amounts and blended over the sharp result by `edge`.
10. **Chromatic Saturation** (0..200%, default 100): Rec.709 luminance mix around the result (0 = grayscale, 100 = unchanged, 200 = doubled chroma). **Chromatic Tint** (-100..100, default 0): positive scales red by 1+0.4t and green by 1-0.4t; negative reverses. **Linear Gamma** converts to pow 2.2 before these two controls and back with pow 1/2.2 when chromatic distortion is active.
11. **Lens Texture** (None, Salt, Water Drops, Dust, Smudges, Scratches; default None) and **Texture Amount** (0..100, default 0): if the optional `texture` image input is available, its Rec.709 luminance is used (normalized over the frame when Stretch Map to Fit is on, else clamped source pixel coordinates); otherwise a deterministic procedural pattern is generated per type. The texture is screen-composited as `out + (1-out)*tex*amount*mask*0.75`. **Texture Layer** (Source, Masks, Effects & Masks) is accepted for parity; all options use the supplied optional input when present.
12. **Texture Mask** uses a central ellipse around Center: `md = hypot(dx/MaskRadius, dy/(MaskRadius*MaskAspect))`, `mask = smoothstep(1, 1 + max(MaskFalloff/100, 0.01)*1.5, md)` (0 inside the mask, 1 outside). **Show Masked Area** multiplies output RGB by this mask so the hidden central region previews as black. **Mask Radius** defaults to 300 px, **Mask Aspect** 1.0, **Mask Falloff** 50.
13. **Legacy** disables newer operations: Additional Lens Distortion, pass averaging (forced to 1), Gaussian/Radial blur, Flatten, and Lens Texture, while keeping core channel distortion/scale/rotation.
14. **Output**: premultiplied RGBA8 at source dimensions; straight result is clamped within output alpha.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 | Main |
| distortion_amount | float | 0 | -8..8 | Main |
| uniform_scale | bool | true | bool | Main |
| scale_x | float | 1 | 0.1..4 | Main |
| scale_y | float | 1 | 0.1..4 | Main |
| rotation | float | 0 | -720..720 deg | Main |
| gaussian_blur | float | 0 | 0..100 | Main |
| radial_blur | float | 0 | 0..100 | Main |
| lens_radius | float | 0 | 0..5000 px | Main |
| edge_falloff | float | 50 | 0..100 | Main |
| blur_filter | enum | "None" | None, Cubic, Bilinear | Main |
| chromatic_saturation | float | 100 | 0..200 | Effect |
| chromatic_tint | float | 0 | -100..100 | Effect |
| red_distortion | float | 0 | -2..2 | Channels |
| green_distortion | float | 0 | -2..2 | Channels |
| blue_distortion | float | 0 | -2..2 | Channels |
| red_scale | float | 1 | 0.1..4 | Channels |
| green_scale | float | 1 | 0.1..4 | Channels |
| blue_scale | float | 1 | 0.1..4 | Channels |
| additional_lens_distortion | float | 0 | 0..100 | Channels |
| flatten | float | 0 | 0..100 | Channels |
| process_alpha | bool | false | bool | Channels |
| lens_texture | enum | "None" | None, Salt, Water Drops, Dust, Smudges, Scratches | Lens Texture |
| texture_layer | enum | "Source" | Source, Masks, Effects & Masks | Lens Texture |
| texture_amount | float | 0 | 0..100 | Lens Texture |
| texture_mask | bool | false | bool | Lens Texture |
| show_masked_area | bool | false | bool | Lens Texture |
| mask_radius | float | 300 | 1..2000 px | Lens Texture |
| mask_aspect | float | 1 | 0.1..10 | Lens Texture |
| mask_falloff | float | 50 | 0..100 | Lens Texture |
| stretch_map_to_fit | bool | true | bool | Lens Texture |
| passes | int | 1 | 1..30 | Lens Texture |
| linear_gamma | bool | false | bool | Lens Texture |
| reverse | bool | false | bool | Lens Texture |
| legacy | bool | false | bool | Lens Texture |

Optional input: `texture` (image role, optional). No host layer linking exists in NinoCut, so Texture Layer is a parity control and the optional input replaces it.

## Presets

`subtle_lens`, `classic_fringe`, `pinwheel`, `radial_smear`, `water_drops_dirty`, `salt_edges`, `flatten_clean`, `reverse_linear`, `high_quality_cubic`, `mask_preview`.

## Clean-room approximations and documented limitations

- The public Universe help page lists controls, directions, examples (rarely ranges) and says internal operation is undocumented. All numeric ranges, defaults, radial formula coefficients (0.22/0.35/0.2), rotation-rate split (1.03/1.00/0.97), pass variation, blur tap counts, texture patterns, mask math and blend formula are clean-room choices, not Red Giant internals.
- Lens Texture options beyond the documented examples Salt and Water Drops are not published; Dust, Smudges and Scratches are clean-room additions. Procedural patterns are deterministic and static (no frame animation).
- Texture Layer host modes (Source / Masks / Effects & Masks) cannot be reproduced without access to host layers; the optional `texture` input is the substitute.
- Blur is an approximation: 5-tap Gaussian cross and 3-tap radial blur around the warped channel coordinates; alpha is not blurred.
- Flatten blends R/B sample values toward green rather than remapping geometry.
- Chromatic Saturation/Tint apply to the whole aberration result (the generated image) rather than to an isolated fringe layer.
- Legacy is a clean-room subset (disables Additional Lens Distortion, passes, blur, Flatten and texture); exact older-version behavior is not published.
- Blur Filter None uses nearest sampling (cheapest); Bilinear/Cubic increase quality but cost significantly more fuel. Gaussian+Radial blur settings add 18 source taps per pixel. Presets with blur are intended for quality work; default/fast presets use nearest or a single filter path.

## Performance and fuel notes

Single pass, no buffers/state. With all geometry controls neutral the aberration loop is skipped and the default preset/direct source path was verified at 1080×1080 in SDK 1.8.0. Non-neutral processing is much more expensive per pixel because of per-channel warping, divisions and sampling:

- **Verified passing:** 64×64 CLI validation for default, all 10 presets and the optional `texture` input; square 256×256 and 512×512 perf checks for 1-pass nearest-filter non-rotated aberration (e.g. `classic_fringe` and `flatten_clean` with `blur_filter=None`, no blur); 1080×1080 for the neutral default.
- **Verified failing during validation:** non-neutral 1-pass nearest aberration at 720×720 and 1080×1080 exhausted the per-call fuel budget; presets using Bilinear/Cubic or blur taps exhaust it earlier at HD sizes. The SDK budget is `min(2,000,000,000, 200,000,000 + width*height*1024)` (~1195 fuel/px at 1080×1080); SDK 1.8.0 bilinear/cubic sampling and trig/loop math are costly.

For large frames prefer `blur_filter=None`, `passes=1`, rotation 0 and blur 0; presets with Bilinear/Cubic or lens blur are intended for modest resolutions or short shots where fuel exhaustion does not occur. If the CLI reports `plugin ... exhausted its fuel budget`, lower the filter quality/pass count or resolution.
