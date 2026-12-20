# BCC+ Frost

NinoCut MainFX effect `com.themikudev.mainfx.bcc_frost` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Frost** (BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Frost makes highlights glow and lowers contrast while softening facial blemishes and wrinkles. The research notes document 25 control entries in 4 groups: Effect controls (View, Detail Smoothing), Mist Group (Blend with Add / Screen modes, Brightness, Blur X, Blur Y, Blur Gang, Color), Color Correct Group (Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue) and Matte Group (Position, Range, Blur, Mix with Original, GPU Rendering). Defaults, ranges and internal algorithms are not stated officially and are clean-room choices documented below.

### Clean-room implementation

A single `rgba8` shader pass:

1. Unpremultiplies the source RGB (alpha is preserved untouched).
2. **Matte**: Rec.709 luma is compared with a smoothstep ramp centred on `matte_position`; half-width `hw = max(matte_range/100 · 0.5, 0.01) + matte_blur/100 · 0.30`. `Matte` view outputs this mask as premultiplied grayscale and ignores the other stages.
3. **Detail Smoothing** (skipped at 0): 5-tap bilateral-style kernel with centre weight 0.36 and four axis neighbours 2 px away at 0.16 each. Each neighbour's weight is multiplied by `exp(-dRGB² / (2σ²))` with `σ = 0.04 + 0.30·ds²` and by its alpha, so contrasty edges and transparent neighbours are preserved while low-contrast fine detail (wrinkles, blemishes) is averaged.
4. **Mist** (skipped when `mist_brightness = 0`): five nearest clamped taps (centre 0.36, four axis taps 0.16 at spacing `blur/100 · 0.07 · min(width,height)`, capped at 128 px). Each tap is unpremultiplied, luma-masked with the matte ramp and alpha-weighted; the accumulated layer is normalised, tinted by `mist_color` and scaled by `mist_brightness/100`. `mist_blur_gang` makes Blur Y follow Blur X. Blend = Screen gives `base + glow - base·glow`; Add gives `base + glow`; both are clamped later.
5. **Color Correct Group**: closed-form hue rotation around luma (degrees), saturation scale around luma, additive brightness, contrast gain around 0.5, gamma exponent `2^(-g)`, temperature (positive cooler/bluer, negative warmer/redder), cyan/magenta offset and per-channel RGB offsets.
6. **Finish**: clamp, Mix with Original (0 = full effect, 100 = original source), re-premultiply by the untouched source alpha.

### Parameters

| Name | Label | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- | --- |
| view | View | enum | Output | Output, Matte | Effect controls |
| detail_smoothing | Detail Smoothing | float | 35 | 0..100 (%) | Effect controls |
| mist_blend | Blend | enum | Screen | Screen, Add | Mist Group |
| mist_brightness | Brightness | float | 100 | 0..200 (%) | Mist Group |
| mist_blur_x | Blur X | float | 25 | 0..100 (%) | Mist Group |
| mist_blur_y | Blur Y | float | 25 | 0..100 (%) | Mist Group |
| mist_blur_gang | Blur Gang | bool | true | bool | Mist Group |
| mist_color | Color | color | #ffffff | color | Mist Group |
| hue | Hue | float | 0 | -180..180 (degrees) | Color Correct Group |
| saturation | Saturation | float | 0 | -100..100 (%) | Color Correct Group |
| brightness | Brightness | float | 0 | -100..100 (%) | Color Correct Group |
| contrast | Contrast | float | 0 | -100..100 (%) | Color Correct Group |
| gamma | Gamma | float | 0 | -100..100 (%) | Color Correct Group |
| temperature | Temperature | float | 0 | -100..100 (%) | Color Correct Group |
| cyan_magenta | Cyan/Magenta | float | 0 | -100..100 (%) | Color Correct Group |
| red | Red | float | 0 | -100..100 (%) | Color Correct Group |
| green | Green | float | 0 | -100..100 (%) | Color Correct Group |
| blue | Blue | float | 0 | -100..100 (%) | Color Correct Group |
| matte_position | Position | float | 55 | 0..100 (%) | Matte Group |
| matte_range | Range | float | 40 | 0..100 (%) | Matte Group |
| matte_blur | Blur | float | 10 | 0..100 (%) | Matte Group |
| mix_with_original | Mix with Original | float | 0 | 0..100 (%) | Matte Group |
| gpu_rendering | GPU Rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Matte Group |

Two parameter names are prefixed for uniqueness while keeping the documented labels: Mist Group's `mist_brightness` ("Brightness") and the Color Correct Group's `brightness`; likewise `mist_blur_x/y/gang` versus the Matte Group's `matte_blur` ("Blur"). Add and Screen are options of `mist_blend`.

### Presets

`soft_frost`, `neutral`, `dreamy_portrait`, `cool_winter_frost`, `warm_glow`, `crisp_skin`, `anamorphic_streak_mist`, `film_grade_frost`, `matte_view`.

### Fuel / performance

- Neutral early-out: Output view with Detail Smoothing 0, Mist Brightness 0, all Color Correct values 0 (or Mix = 100) is a zero-tap passthrough; Matte view is a zero-tap diagnostic.
- The Detail Smoothing 5-tap loop is skipped at 0; the Mist 5-tap loop is skipped at Brightness 0. Hue and gamma are skipped when zero.
- At most 5 nearest taps per kernel (one for smoothing, one for mist), one pass, no intermediate buffers, no persistent state; blur spacing capped at 128 px.

### Clean-room approximations and limitations

- Only the control list is documented officially; all defaults, ranges and the internal algorithms above are clean-room approximations, not pixel-identical to Continuum.
- Detail Smoothing uses a fixed 2 px 5-tap bilateral-style kernel instead of a multi-scale edge-aware filter.
- `matte_blur` widens the matte ramp analytically instead of running a separate matte blur pass (fuel budget); the 5-tap glow kernel adds spatial softness.
- Mist glow is computed from source highlights via the matte ramp; masking (Mocha/Pixel Chooser), Compare Mode and GPU float rendering are not implemented; `gpu_rendering` is parity-only.
- Output is source-sized RGBA8; alpha is preserved and RGB is processed unpremultiplied.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
