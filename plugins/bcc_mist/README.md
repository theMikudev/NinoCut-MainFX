# BCC+ Mist

NinoCut MainFX effect `com.themikudev.mainfx.bcc_mist` — a clean-room, single-file remake of the documented Boris FX Continuum 2027 effect **BCC+ Mist** (BCC Optical Diffusion), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs, presets or assets were used.

## Behavior

BCC+ Mist belongs to the BCC Optical Diffusion category and reduces contrast while giving highlights a glow. It also softens blemishes and wrinkles on the face. The research notes list only the View control (Output / Matte); every other control, default and range below is a clean-room choice that implements the documented behavior.

### Clean-room implementation

A single `rgba8` shader pass:

1. Unpremultiplies the source RGB (alpha is preserved untouched).
2. **Matte**: Rec.709 luma is compared with a smoothstep ramp centred on `position`; half-width `hw = max(range/100 · 0.5, 0.01) + matte_blur/100 · 0.30`. `Matte` view outputs this mask as premultiplied grayscale and ignores the other stages.
3. **Softness** (skipped at 0): 5-tap bilateral-style kernel with centre weight 0.36 and four axis neighbours 2 px away at 0.16 each, weighted by `exp(-dRGB² / (2σ²))` with `σ = 0.04 + 0.30·s²` and by neighbour alpha, preserving edges and transparent neighbours while smoothing low-contrast fine detail.
4. **Highlight glow** (skipped when `brightness = 0`): five nearest clamped taps (centre 0.36, four axis taps 0.16 at spacing `blur/100 · 0.07 · min(width,height)`, capped at 128 px). Each tap is unpremultiplied, luma-masked with the matte ramp and alpha-weighted; the accumulated layer is normalised, tinted by `color` and scaled by `brightness/100`. `blur_gang` makes Blur Y follow Blur X. Blend = Screen gives `base + glow - base·glow`; Add gives `base + glow`.
5. **Contrast reduction** (skipped at 0): tones are compressed around mid-gray 0.5 by factor `1 - 0.5·cr` with an added shadow lift `+ 0.04·cr`, so blacks rise and whites fall smoothly.
6. **Finish**: clamp, Mix with Original (0 = full effect, 100 = original source), re-premultiply by the untouched source alpha.

### Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte | Effect controls |
| softness | float | 30 | 0..100 (%) | Effect controls |
| contrast_reduction | float | 25 | 0..100 (%) | Effect controls |
| blend | enum | Screen | Screen, Add | Mist Group |
| brightness | float | 100 | 0..200 (%) | Mist Group |
| blur_x | float | 30 | 0..100 (%) | Mist Group |
| blur_y | float | 30 | 0..100 (%) | Mist Group |
| blur_gang | bool | true | bool | Mist Group |
| color | color | #ffffff | color | Mist Group |
| position | float | 55 | 0..100 (%) | Matte Group |
| range | float | 40 | 0..100 (%) | Matte Group |
| matte_blur | float | 10 | 0..100 (%) | Matte Group |
| mix_with_original | float | 0 | 0..100 (%) | Matte Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Matte Group |

### Presets

`soft_mist`, `neutral`, `dreamy_glow`, `skin_softening`, `cool_haze`, `warm_halation`, `anamorphic_mist`, `low_contrast_film`, `matte_view`.

### Fuel / performance

- Neutral early-out: Output view with Softness 0, Brightness 0, Contrast Reduction 0 (or Mix = 100) is a zero-tap passthrough; Matte view is a zero-tap diagnostic.
- The Softness 5-tap loop is skipped at 0; the glow 5-tap loop is skipped at Brightness 0.
- At most 5 nearest taps per kernel (one for softness, one for glow), one pass, no intermediate buffers, no persistent state; blur spacing capped at 128 px.

### Clean-room approximations and limitations

- Only `View` (Output / Matte) is documented on the official page; Softness, Contrast Reduction, Blend, Brightness, Blur X/Y/Gang, Color, Position, Range, Blur and their defaults/bounds are clean-room controls.
- Softness uses a fixed 2 px 5-tap bilateral-style kernel instead of a multi-scale skin-smoothing filter.
- `matte_blur` widens the matte ramp analytically instead of running a separate matte blur pass (fuel budget); the 5-tap glow kernel adds spatial softness.
- Masking (Mocha/Pixel Chooser), Compare Mode and GPU float rendering are not implemented; `gpu_rendering` is parity-only.
- Output is source-sized RGBA8; alpha is preserved and RGB is processed unpremultiplied.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
