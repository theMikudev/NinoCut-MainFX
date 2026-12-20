# Heatwave

NinoCut MainFX effect `com.themikudev.mainfx.universe_heatwave` — a clean-room remake of Maxon/Red Giant **Universe — Heatwave** (catalog `fx-rg-universe-heatwave`, category Distortions), implemented only from public documentation notes in `research/parts/redgiant_u02.md`. No Red Giant source code, binaries or presets were used.

## Behavior

A self-animating heat-haze refraction with an independent procedural blur map and an optional isolating mask.

### Clean-room model

1. **Coverage coordinates** — `nx = ((x+0.5)/W - 0.5) * aspect * (100/HeatSize) + cos(FlowDirection) * t`, `ny = ((y+0.5)/H - 0.5) * (100/HeatSize) + sin(FlowDirection) * t` with `t = time * FlowSpeed * 0.35`. Positive Flow Direction moves features in that screen direction as `time` advances (90 = upward).
2. **Heat noise** — a style field (Default: `2*fbm2-1`; Billowed: `(abs(2*fbm2-1)-0.5)*2`; Ridged: `1-2*abs(2*fbm2-1)`) plus a scaled detail fbm (frequency `1 + HeatDetailScale/100`, weight `0.45*HeatDetailAmount`), normalized to [-1, 1]. Two decorrelated samples (`(nx,ny)` seed 11 and `(nx+23.7, ny+41.3)` seed 29) produce the displacement vector.
3. **Distortion** — amplitude `HeatIntensity/100 * 0.02 * min(W,H) * prominence`, where `prominence = mix(1.35, 0.25, HeatBias/100)` (bias up to 100 = subtler, lower = more prominent). Displacement is `(hx * amp, hy * 1.25 * amp) * mask`. The displaced pixel is read with **one nearest lookup** (`filter=0`, clamp wrap). If intensity is zero or the mask is zero, the source is copied via early-out.
4. **Blur map** — its own procedural field `hw_blurfield` at fixed 2-per-frame-height frequency moving along the flow at 0.6x speed, with Blur Detail Amount/Scale. Blur Feather softens the 0.5 threshold (`smoothstep(0.5 - 0.45*f, 0.5 + 0.45*f, b)`; 0 = hard step). Blur radius in pixels = `BlurAmount/100 * BlurSize * 0.35 * prominence * bmap * mask`. When the radius is at least 0.25 px and Blur Quality > 1, `Blur Quality` taps (golden-angle spiral inside the radius) are averaged together with the center sample; otherwise only the single nearest heat sample is used. Blur Amount 0 skips all extra taps.
5. **Mask** — center `(PointA + PointB)/2 + MaskPosition`, half-width `Radius * MaskScale`, half-height `|B.y - A.y|/2 * MaskScale`. Metric is `hypot(dx, dy)` (Ellipse) or `max(|dx|, |dy|)` (Rectangle). `mask = 1 - smoothstep(1 + shift - fw, 1 + shift + fw, metric)` with `shift = 0.35 * FeatherSize` and `fw = 0.015 + 0.18*|FeatherSize|`; positive Feather Size pushes the gradient outward (larger mask), negative pulls it toward the center. Invert swaps mask to `1 - mask`.
   - Shape = Layer: if the optional `mask` input is supplied, the channel (Alpha, or Luminance of the premultiplied matte) is thresholded at `0.5 + 0.28*FeatherSize` with softness `max(0.02, fw)`; if no input is connected it falls back to Ellipse. `mask_layer` / layer pickers do not exist in NinoCut and are represented by the optional input.
6. **Output modes** — Final Image (refracted/blurred footage masked by the isolating mask), Distortion (isolated heat field as grayscale `0.5 + 0.5*(hx+hy)/√2`), Blur (blur map as grayscale), Mask (isolating mask as grayscale, alpha 1), Mask Overlay (final image with a 50% translucent red mask overlay). Diagnostic outputs use alpha 1; Final Image preserves premultiplied source alpha.

Output is premultiplied RGBA8 at source dimensions.

## Parameters

24 parameters across Distortion / Distortion Settings / Heat Blur Settings / Mask Options / Output: `wave_type`, `heat_intensity`, `flow_direction`, `flow_speed`, `blur_amount`, `heat_size`, `heat_detail_amount`, `heat_detail_scale`, `blur_size`, `blur_feather`, `blur_detail_amount`, `blur_detail_scale`, `blur_quality`, `shape`, `invert`, `point_a`, `point_b`, `radius`, `feather_size`, `mask_channel`, `mask_scale`, `mask_position`, `output`, `heat_bias`. Plus optional input `mask` (matte). See `marketplace.json` for types, defaults, ranges and descriptions.

## Presets

`default`, `subtle_haze`, `strong_water`, `billowed_heat`, `ridged_ripple`, `wide_soft_blur`, `isolated_ellipse`, `inverse_edges`, `distortion_preview`, `blur_map_only`.

## Clean-room approximations and limitations

- Documentation lists the controls, Wave Type names, Heat Intensity examples (10 realistic, 100 jiggling water), Heat Detail Scale 0..400, Blur Size examples 20/70, Blur Amount examples 1/100, Shape options and Output names, but no defaults, ranges for most controls, noise formulas, mask math, or Heat Bias polarity scale. All formulas, ranges, defaults, seed values and 10 presets are clean-room choices.
- Flow Direction/Flow Speed ranges (degrees -180..180; speed 0..10), Heat Bias default 50, and the mask geometry (Radius as normalized half-width, Point A/B vertical extent) are assumptions.
- "Layer" shape cannot reference a comp layer in NinoCut; it uses the optional `mask` input (matte) and falls back to Ellipse if not connected. Mask Channel only applies to that input.
- Distortion uses a single nearest source lookup (no bilinear/bicubic filtering); blur adds up to 16 spiral taps only when Blur Amount/Size yield a visible radius and Blur Quality > 1. Blur Quality 1 performs no averaging.
- Blur map spatial scale is fixed (2 cycles per frame height) and Blur Size controls the blur radius; this is a clean-room interpretation of the documented settings.
- The distortion/blur/mask preview modes output diagnostic grayscale (alpha 1) rather than footage.

## Build

Built with NinoCut Plugin SDK 1.8.0: `Build.exe --dir plugins/universe_heatwave --check --json` and `--out <path>/plugin.wasm --no-package --json`.
