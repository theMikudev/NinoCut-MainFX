# LightLeak

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_lightleak` (clean-room remake of Boris FX Sapphire 2027 **LightLeak**, `S_LightLeak`, category LensFlares). Output is `rgba8`, same dimensions. The current layer is the background; an optional **`mask`** input limits the effect.

LightLeak renders three independently adjustable procedural light-leak elements, sums them, grades the combined leak, and composites it with the background.

## Clean-room light-leak math

- **Element geometry**: each enabled element is an ellipse with radii `rx = max(Size*0.25*width, 0.5px)` and `ry = rx*Rel Height`. Its center is `(0.5*width + (Center.x + Shift.x)*width, 0.5*height + (Center.y + Shift.y)*width)` plus travel along `Angle` (degrees): over the clip the element passes through Center at the midpoint, `phase = time*Speed/duration - 0.5`, travel offset `= phase*2*Speed_e*1.2*width` px along `(cos(angle), sin(angle))`. Optional Random Motion adds per-element noise wobble `(noise1(...)-0.5)*2*RandomMotion*0.35*width` px.
- **Distance and noise**: `d = hypot((px-cx)/rx, (py-cy)/ry)`. When Noise Amp > 0, fractal value noise is sampled in element-local width-normalized coordinates with frequency `Noise Freq` (x) and `Noise Freq * Noise Freq Rel Y` (y), boiled by `time*Speed*Noise Boil Speed`, with `1+round(Noise Detail*3)` octaves (1..4, amplitude halved per octave, normalised to [0,1]). The noise modulates the radial coordinate: `d_eff = d*(1 + 0.30*Noise Amp*(2*noise-1))`.
- **Color ramp**: `dc = clamp(d_eff,0,1)`; `t1 = smoothstep(-sw, Midpoint+sw, dc)`, `t2 = smoothstep(Midpoint-sw, 1+sw, dc)` with `sw = max(0.12*Softness, 0.001)`; color = `mix(mix(Center Color, Mid Color, t1), Outer Color, t2)`. Edge alpha is `1 - smoothstep(1-w, 1+w, d_eff)` with `w = max(0.3*Softness, 0.002)`. Brightness scales each element's contribution.
- **Global grading**: leak sum × Scale Lights × Flicker × Color. Flicker = `max(0, 1 + Flicker Amp*(2*noise1(time*Speed*Flicker Freq + seed*13.7, seed+2.3)-1))`. Saturation mixes toward Rec.709 luma. Hue Shift rotates RGB hue in YIQ space by `2π*Hue Shift` revolutions. Gamma applies `pow(v, 1/Gamma)` to each leak channel. Leak RGB is clamped to [0,4].
- **Combine**: background is scaled by Bg Brightness. Screen = `bg + leak - bg*leak`, Add = `bg + leak`, Leaks Only = leak only (no background, no background glow).
- **Glow**: when Glow Brightness > 0 and not Leaks Only, a compact bright-pass of the background is computed from 5 nearest taps (center weight 0.36 + 4 axial taps weight 0.16 at radius `Glow Width*0.25*width`); taps brighter than Glow Threshold contribute `c*(luma-threshold)/luma`; the weighted sum × Glow Brightness is added to the combined result.
- **Finish**: RGB is clamped to [0,1], then `Offset Darks` adds `od*max(1-c,0)`. Affect Alpha raises output alpha by `clamp(max(leakRGB)*Affect Alpha,0,1)` (added to background alpha, or used as alpha in Leaks Only). RGB is clamped to output alpha in Normal mode. All Opaque unpremultiplies the background and outputs alpha 1; As Premult shares the Normal premultiplied path.

## Parameters

Global parameters (element parameters repeat per element 1..3 with suffix `1`, `2`, `3`):

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| scale_lights | float | 1 | 0..8 | Scales leak brightness. |
| offset_darks | float | 0 | -8..2 | Adds gray to darker regions (negative increases contrast). |
| color | color | #ffffff | color | Overall leak color multiplier. |
| hue_shift | float | 0 | -4..4 | Hue shift in revolutions. |
| saturation | float | 1 | -2..8 | Saturation scale (0 = monochrome). |
| gamma | float | 1 | 0.1..4 | Leak gamma (pow(v, 1/Gamma)). |
| speed | float | 1 | 0..20 | Scales travel speed and evolution of all elements. |
| shift | vec2 | [0, 0] | any | Translates all elements. |
| flicker_amp | float | 0.2 | 0..4 | Brightness flicker amount (0 = off). |
| flicker_freq | float | 4 | 0..20 | Flicker frequency. |
| random_motion | float | 0 | 0..4 | Random element wobble (0 = off). |
| random_frequency | float | 4 | 0..20 | Random motion frequency. |
| seed | float | 0.123 | 0..1000 | Seed for flicker/motion/noise. |
| bg_brightness | float | 1 | 0..4 | Background brightness before combining. |
| combine | enum | Screen | Screen, Add, Leaks Only | How the leak combines with the background. |
| affect_alpha | float | 1 | 0..4 | Leak contribution to output alpha. |
| glow_brightness | float | 1 | 0..4 | Glow brightness (0 disables the 5 glow taps). |
| glow_width | float | 0.4 | 0..2 | Glow tap radius = Glow Width*0.25*frame width. |
| glow_threshold | float | 0.8 | 0..4 | Luma threshold for glow contribution. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity model. |
| mask_use | enum | Luma | Luma, Alpha | Channel used for the optional mask. |
| invert_mask | bool | false | bool | Inverts the mask. |
| blur_mask | float | 0.05 | 0..4 | Parity only; mask unsmoothed. |

Element parameters (n = 1, 2, 3):

| Name | Type | Element 1 / 2 / 3 defaults | Range | Description |
| --- | --- | --- | --- | --- |
| elementN_enable | bool | on / off / off | bool | Turns the element on/off. |
| sizeN | float | 2 / 2 / 0.25 | 0..8 | Horizontal radius = Size*0.25*frame width. |
| rel_heightN | float | 2 / 2 / 1 | 0.05..8 | Vertical radius scale. |
| brightnessN | float | 0.2 / 1 / 1 | 0..8 | Element brightness. |
| speedN | float | 1 / 1 / 1 | 0..8 | Travel distance along Angle. |
| angleN | float | 175 / 175 / 175 | -360..360 deg | Motion path angle. |
| centerN | vec2 | [0,0] / [-0.5,-0.5] / [0.5,0.5] | any | Path center (normalized, 0 = frame center). |
| outer_colorN | color | #ffff26 / #40261a / #333300 | color | Outer edge color. |
| mid_colorN | color | #ffb34d / #b31f38 / #8c6600 | color | Mid color. |
| center_colorN | color | #ff1a00 / #ffffff / #ffb300 | color | Center color. |
| midpointN | float | 0.5 | 0..1 | Mid color location. |
| softnessN | float | 0.4 | 0..8 | Gradient / edge softness. |
| noise_ampN | float | 2 / 1 / 0.5 | 0..8 | Noise amount (0 skips noise). |
| noise_freqN | float | 1.5 / 3 / 1 | 0..50 | Noise frequency. |
| noise_freq_rel_yN | float | 1 | 0.01..16 | Relative vertical noise frequency. |
| noise_detailN | float | 0 / 0 / 0 | 0..1 | Noise octave detail (1..4 octaves). |
| noise_boil_speedN | float | 1 / 0 / 0 | 0..20 | Noise boiling speed. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | White uses the leak result, black keeps the source (Luma/Alpha, Invert Mask). |

## Presets

| Preset | Description |
| --- | --- |
| default_amber_leak | Element 1 amber/red leak, Screen, Glow on. |
| warm_streak | Larger diagonal amber streak with stronger noise. |
| crimson_double | Elements 1 + 2, amber core plus crimson/white leak. |
| full_three_add | All three elements, brightened, Add combine. |
| leaks_only_glow | Leaks Only composite from two elements. |
| hue_teal | Hue-shifted teal variant with boosted saturation. |
| slow_flicker | Slow motion, stronger flicker and random wobble. |
| mono_gamma | Monochrome high-gamma leak from elements 1 and 3. |

## Clean-room approximations and fuel

- Elements are analytic elliptical multi-stop gradients broken up by fractal value noise; they are not pre-rendered plates, so the exact Sapphire shapes differ.
- Glow is a compact 5-tap bright-pass of the **background only** (not of the procedural leak), skipped when Glow Brightness is 0 or Combine is Leaks Only; leaks carry their own soft analytic falloff and edge softness.
- Noise uses 1..4 noise3 octaves per active noisy element only (Noise Amp > 0); each octave is one noise3 sample. Random motion adds 2 noise1 samples per active element only when Random Motion > 0. Glow adds 5 nearest source taps only when Glow Brightness > 0 and combine is not Leaks Only. Single shader; no spatial loops besides the 3-element sequence, octave loops and 5 glow taps.
- Blur Mask is stored for parity only; the mask is evaluated unsmoothed at the pixel.
