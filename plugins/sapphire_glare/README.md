# Glare

Clean-room NinoCut MainFX v3 implementation of the Boris FX Sapphire 2027 **Glare** effect (plug-in identifier `S_Glare`, Sapphire Glints & Glares / Lighting; catalog entry `fx-sapphire-glare`). Built from the public controls and behavior in `research/parts/third_sapphire.md`. No Sapphire code, `s_glares.text` style files or assets were copied; the glare gather kernel and style table are an original clean-room approximation.

## Behavior

Composites rainbow halos and/or glint-like rays wherever the source is brighter than a threshold. Source highlights above the threshold are extracted, optionally matted, smoothed, then each output pixel gathers light from halo, core and ray taps. The gathered light is color graded and added (or Convolve-blended) onto the source-over-background base. Best on dark images with a few bright spots.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| style | enum | Classic Halo | Classic Halo, Star Burst, Anamorphic, Cross Flare, Ring Halo, Wide Burst, Soft Chromatic | Clean-room style table (Sapphire uses numeric style ids / s_glares.text). |
| convolve | bool | false | bool | Screen-like blend instead of Add. |
| brightness | float | 1 | 0..20 | Scales all glare brightness. |
| scale_colors | color | #ffffff | color | RGB multiplier on gathered glare. |
| saturation | float | 1 | -2..8 | Saturation of glare elements. |
| hue_shift | float | 0 | -1..1 | Hue rotation in revolutions. |
| threshold | float | 0.8 | 0..4 | Highlight generation threshold. |
| threshold_add_color | color | #000000 | color | Extra per-color threshold (dot product). |
| threshold_blur | float | 0.0896 | 0..1 | Widens/smooths threshold ramp and cross-blur radius. |
| size | float | 0.8 | 0..8 | Scales glare radius. |
| rel_height | float | 1 | 0.05..8 | Vertical scale of glare ellipses. |
| rotate | float | 0 | -360..360 | Rotates ray elements in degrees. |
| rays_num_scale | float | 1 | 0..4 | Number of ray axes / ray gain. |
| rays_length | float | 1 | 0..4 | Scales ray length. |
| rays_thickness | float | 1 | 0..4 | Thickens rays via cross-blur spread. |
| blur_glare | float | 0 | 0..1 | Blurs glare before combining. |
| glare_res | enum | Full | Full, Half, Quarter | Lower "res" approximations via slightly wider cross blur. |
| affect_alpha | float | 1 | 0..4 | Adds glare opacity to output alpha. |
| glare_from_alpha | float | 0 | 0..1 | Mix between RGB highlights and alpha-generated grayscale glare. |
| glare_under_source | float | 0 | 0..1 | Composite source over glares instead of over base. |
| source_opacity | float | 1 | 0..1 | Source layer opacity when compositing. |
| bg_brightness | float | 1 | 0..4 | Scales supplied background brightness. |
| invert_matte | bool | false | bool | Invert supplied matte. |
| matte_type | enum | Luma | Luma, Color, Alpha | How the matte input scales source before glare generation. |
| expand_borders | bool | false | bool | Approximate transparent padding (same output size). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity handling. |

Optional inputs: **background** (role image; clip combined with glares; if absent, background is transparent and the source is combined with glares), **matte** (role matte; scales the source before glares are generated).

## Clean-room formulas and approximations

- **Pass 1 `gl_prep` (highlight extraction):** identical threshold logic to the suite's clean-room Glow: brightness = max source channel (straight in Normal mode, premultiplied/clamped in As Premult and All Opaque), effective threshold = `Threshold + max(0, dot(evalRGB, ThresholdAddColor))`, highlight weight `w = clamp((brightness - te + 0.15*TB) / max(1 - te + 0.3*TB, 0.001), 0, 1)` softened by smoothstep mixed with Threshold Blur `TB`. RGB glare source = `clamp(RGB) * matteFactor * w`. Alpha source uses the same threshold on source alpha (Threshold Add Color contributes its channel average) multiplied by matte brightness; RGB and alpha sources are mixed by Glare From Alpha.
- **Matte:** active only when the matte input is available and not all-zero. Invert Matte maps RGB to `clamp(matteAlpha - matteRGB)` and alpha to `1 - matteAlpha`. Luma factor = Rec.709 luminance of matte RGB, Alpha factor = matte alpha, Color factor = matte RGB per channel. Matte scales the source before glare generation and never clips the resulting glares.
- **Pass 2 `gl_soft`:** 5-tap cross smoothing `0.36*center + 0.16*(4 neighbours)` at radius `clamp(0.5 + 9*Threshold Blur + 14*Blur Glare + max(Rays Thickness - 1, 0)*Size*min(w,h)*0.004, 0.5, 32)` px, further scaled by 1.0/1.4/2.0 for Glare Res Full/Half/Quarter. This stands in for threshold blur, Blur Glare and lower-resolution glare rendering.
- **Pass 3 `gl_gather` (20 taps):** base radius `R = min(w,h) * (0.02 + 0.07*Size)` px; rays length `L = R * (0.8 + 1.7*Rays Length)`. 8 halo taps in 8 directions on an ellipse with radius `R*haloScale` and vertical axis multiplied by Rel Height; 4 core taps at `0.2*R`; 4 ray axes (0°, 45°, 90°, 135°) x 2 directions at distance `L` rotated by Rotate. Style table (halo weight / halo radius scale / core weight / rays weight / axis weights H,V,Diag): Classic Halo 1.0/1.0/0.5/0.2, H1 V1 D0.35; Star Burst 0.28/0.55/0.8/1.05, H1 V1 D1.15; Anamorphic 0.24/0.42/0.6/0.3, H2.4 V0.15 D0.06; Cross Flare 0.52/0.66/0.6/0.95, H1 V1.1 D0.7; Ring Halo 1.35/1.35/0.25/0.08, all 1; Wide Burst 0.58/0.82/0.7/0.9, all 1; Soft Chromatic 0.95/1.2/0.72/0.38, all 1 with per-channel radial offsets x0.88/1.0/1.12 (rainbow fringe). Rays Num Scale selects 1 axis (<0.25), 2 axes horizontal+vertical (<0.75) or 4 axes, and boosts ray gain by `1 + 0.45*(Rays Num Scale - 1)` above 1. Per-channel samples use the style's channel radial factor for chromatic styles and 1 otherwise.
- **Grade:** gathered glare -> Scale Colors -> Saturation around Rec.709 luma -> Hue Shift via YIQ rotation by `2*pi*Hue Shift` -> Brightness -> clamp negative to 0.
- **Composite:** source layer RGB = clamp(premult RGB)*Source Opacity, layer alpha = source alpha*Source Opacity (All Opaque uses alpha 1). Background is sampled from the optional input, multiplied by Bg Brightness (absent or all-zero falls back to transparent). Base = source layer over background. Convolve off: base + glare; on: `base + glare*(1 - clamp(base,0,1))`. Glare Under Source mixes toward `sourceLayer + (background + glare)*(1 - sourceAlphaLayer)`. Glare alpha = clamp(max(glare RGB)*Affect Alpha, 0, 1); output alpha = baseAlpha + glareAlpha*(1 - baseAlpha), forced to 1 for All Opaque. Final RGB clamped to `[0, outputAlpha]` (valid premultiplied RGBA8).
- **Caps/approximations:** Style is a 7-entry enum instead of Sapphire's numeric style ids and custom `s_glares.text` definitions. Expand Borders cannot change dimensions, so outside-frame taps read zero (clamped highlight buffer is zero beyond the frame only when there are no bright border pixels; output stays same-size). Glare Res Half/Quarter do not downsample; they widen cross blur. Rays are single-distance gathers (one tap per ray direction) rather than full radial profiles, so rays appear as glint-like lobes around highlights. Preset/format/host UI controls (Mocha, OCIO, Show Size widget) are outside this plugin.
- **Fuel:** 3 passes + final shader (4 of max 8). `gl_prep` uses 4 matte nearest samples; `gl_soft` uses 15 bilinear highlight samples (5 taps x RGB); `gl_gather` uses 20 taps x 3 channel samples (60 bilinear samples) and early-outs when Brightness is 0 or Size is 0. Total is comparable to the suite's existing light-ray/glow plugins; work is bounded and fits the host budget (200M + 1024 per pixel, capped at 2B).

## Presets

- **documented_defaults** - Documented Sapphire defaults (Classic Halo).
- **star_burst** - Strong multi-axis star glare.
- **anamorphic_blue** - Long horizontal cool-blue streaks.
- **cross_flare** - Four-point cross flare.
- **ring_halo** - Large rainbow ring halo.
- **wide_burst** - Dense wide burst.
- **rainbow_chromatic** - Saturated chromatic halo.
- **convolve_soft** - Convolve-blended horizontal glare.
- **alpha_glare** - Grayscale glares from source alpha.

## CLI example

```pwsh
ninocut render start project.json --output out/glare.png --frame 0 ^
  --effect-plugin com.themikudev.mainfx.sapphire_glare --effect-preset star_burst ^
  --effect-input background=back.png --effect-input matte=matte.png ^
  --session-id <ID> --json
```

## Build

```pwsh
Build.exe --dir . --check --json
Build.exe --dir . --out ..\..\..\ninocut-fx-test\wave8\sapphire_glare\plugin.wasm --no-package --json
```

SDK: NinoCut plugin SDK 1.8.0 (manifest `ninocut.plugin/v3`, ABI `ninocut.effect/v2`). License: MIT.
