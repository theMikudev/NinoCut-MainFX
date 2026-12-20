# BokehLights

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_bokehlights` (catalog `fx-sapphire-bokehlights`, vendor Boris FX Sapphire 2027, category Other Lighting, plug-in id S_BokehLights, Lighting submenu). Built from the public Boris FX documentation summary, documented inputs and documented control table; internal formulas are clean-room definitions below.

## Behaviour

BokehLights generates randomized, out-of-focus light spots that move around the screen, combining them with the Source clip and optionally scaling each light by a Matte input at the light centre.

### Coordinates and determinism

- Coordinates are frame-centred and normalised by `min(width, height)` (smaller frame dimension = 1). Lights are placed across the frame with 20% overscan: `(hash - 0.5) * aspect * 1.2`.
- Every light `i` (0..Lights-1) derives all randomness deterministically from one `hash1(i * 7.31 + Seed * 53 + 7)` value per light, split into independent-looking sub-values with `fract(h * c + k)`; the same Seed repeats exactly and the result is a pure function of frame/time and parameters (no ambient clock).

### Light placement, drift and size

- **Drift Speed / Drift Distance / Drift Smoothness**: horizontal and vertical drift `= DriftDistance * 0.5 * mix(jitter, wave, DriftSmoothness)` in frame units, where `wave = 1 - 4*|fract(time*DriftSpeed*f_i + phase_i + offset) - 0.5|` is a smooth triangle wave (-1..1) and `jitter` is a hash-derived value held per step `floor(time*DriftSpeed*6 + phase_i*13)` (jerky shaking when Drift Smoothness = 0). Only active when Drift Distance > 0 and Drift Speed > 0.
- **Shift Start / Shift Speed**: global translation `ShiftStart + ShiftSpeed * time` added to every light position.
- **Size**: base radius `Size * 0.15 * min(width, height)` pixels. **Vary Size**: radius factor `max(0.05, 1 + VarySize * (2r - 1))`. **Drift Size Speed / Drift Size Distance**: factor `max(0.05, 1 + 0.5 * DriftSizeDistance * wave)` where `wave = 1 - 4*|fract(time*DriftSizeSpeed*(0.6 + 0.4*phase) + phase*3.1) - 0.5|`.
- **Rel Height**: vertical radius = radius * RelHeight (circles become ellipses).

### Iris shape and profile

- **Shape**: `Circle` or a regular n-sided polygon (3..10 sides). Polygon boundary radius at angle `theta`: `r_poly = cos(pi/n) / max(cos(((theta + Rotate) mod 2*pi/n) - pi/n), 0.0001)` (corners at 1, side midpoints at `cos(pi/n)`).
- **Roundness**: 0 = flat-sided polygon; 0..1 interpolates toward a circle (`mix(r_poly, 1, Roundness)`); below 0 raises the boundary to `r_poly^(1 - 2*Roundness)` (sides squeezed inward -> star); above 1 uses `r_poly^(1/Roundness)` (sides bulge outward -> flowery shape). No effect for Circle.
- **Rotate**: rotates the polygon in degrees.
- Normalised radius `r = hypot(local) / r_shape`, where local coordinates are `(dx, dy / RelHeight) / radius` in frame units.
- **Lens Noise**: when > 0 and `r < outer + 0.4`, boundary radius is divided by `max(0.05, 1 + LensNoise * (noise2(nx, ny, seed_i) - 0.5) * 1.5)`, with `nx = local.x * NoiseFreq * NoiseFreqRelX * 4 + i*17.3`, `ny = local.y * NoiseFreq * 4 + phase*5`. Noise Freq / Noise Freq Rel X are ignored when Lens Noise is 0.
- **Bokeh and Softness**: edge fade width `ew = clamp(0.5*|Bokeh| + 6*Softness, 0.01, 0.95)`, outer end `outer = 1 + 8*Softness`. Positive Bokeh widens the soft outer edge; negative Bokeh additionally multiplies the profile by `smoothstep(0, 0.7*clamp(-Bokeh, 0.05, 1) + 0.05, r)`, darkening the centre into a ring. Base profile per channel: `p = (1 - smoothstep(1 - ew, outer, r_c)) * centre`. Softness also widens the outer halo.
- **Chroma Distort**: edge-dependent chromatic aberration: `cd = 0.12 * ChromaDistort * radial^2` where radial = 0 at frame centre and 1 at the frame corner; red profile radius scaled by `1 + cd`, blue by `1 - cd` (multipliers combined with Color Fringing).
- **Color Fringing**: per-channel focal size: red multiplier `1 + 0.25*ColorFringing`, blue `1 - 0.25*ColorFringing`. The resulting radial multipliers scale the light radius for the red and blue profiles (clean-room radial approximation of per-channel focus).
- **Bounding cull**: lights are skipped when the pixel is outside the light's bounding box `radius * (outer + 0.25 + 0.5*LensNoise)` (scaled by Rel Height vertically).

### Light colour, flicker, matte and source tint

- **Color** (RGB, clamped 0..1) with **Vary Hue**: rotates each light's colour around neutral by `(r - 0.5) * 2*pi * VaryHue` (up to +/-0.5 revolution). **Vary Saturation**: chroma scale `max(0, 1 + VarySaturation*(2r - 1))` around Rec.709 luma. **Vary Brightness**: brightness factor `1 + VaryBrightness*(2r - 1)`.
- **Flicker**: when Flicker Amp and Flicker Speed > 0: phase `= time*FlickerSpeed*(0.4 + 0.8*phase_i) + phase_i*3`; smooth signal `1 - 2*|fract(phase) - 0.5|` (triangle wave 0..1); spike signal `smoothstep(0.45, 0.85, noise1(phase*0.35 + phase_i*7, seed_i))`; signal = `mix(smooth, spikes, FlickerRandomness)`; brightness *= `max(0, 1 + FlickerAmp*(signal - 0.6))`. Randomness 0 = constant small variation; 1 = steady spells with occasional large spikes.
- **Matte** (optional `matte` input): blurred by **Blur Matte** (Gaussian spacing `= BlurMatte * 0.25 * min(width, height)` px, fixed 5-tap separable kernel, weights `exp(-0.5*k^2)`; no blur when < 0.001). At each light centre (offset from the current pixel), the blurred matte is sampled (clamped) and, after **Invert Matte** (1 - value), scales the light by **Matte Type**: Luma = Rec.709 luminance of straight RGB; Color = matte RGB per channel; Alpha = matte alpha. Omitted input = no scaling. Matte is sampled at the light centre, so a black/white mask obscures lights and a colour matte colorises them.
- **Use Source Color / Smooth Source Color**: Source RGB is blurred (Gaussian spacing `= SmoothSourceColor * 0.125 * min(width, height)` px, fixed normalised 5-tap separable kernel, weights `exp(-0.5*k^2)`, k = -2..2) and each light colour is multiplied by `mix(1, smoothedSourceRGB, UseSourceColor)`; Smooth Source Color is ignored when Use Source Color = 0.

### Composite

- Light accumulation: `light = color * Brightness * flicker/brightness factors * profile_c * matte_c * sourceTint_c`, summed over all lights (unclamped floats).
- Source layer opacity modes: `Normal` unpremultiplies source RGB by alpha; `All Opaque` treats stored RGB as opaque (alpha 1); `As Premult` uses stored premultiplied RGB directly.
- **Combine**: `Screen`: `base + light - base*clamp(light, 0, 1)`; `Add`: `base + light`; `Lights Only`: `light`. Straight result clamped 0..1.
- **Affect Alpha**: `la = clamp(max(lightRGB) * AffectAlpha, 0, 1)`; output alpha = `clamp(baseAlpha + la*(1 - baseAlpha), 0, 1)` where baseAlpha = source alpha (0 for Lights Only), forced to 1 in All Opaque. Output RGB is premultiplied by output alpha (RGBA8, same dimensions).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 0.5 | 0..8 | Overall brightness of the lights. Default 0.5; documented range 0 or greater, clean-room cap 8. |
| color | color | [1,1,0.3] | color | Overall color of the lights (RGB multiplier). Documented default rgb [1, 1, 0.3]. |
| vary_hue | float | 0 | 0..1 | Randomly varies the hue of each light by up to +/-0.5 revolution (RGB rotation around neutral). Default 0, range 0..1. |
| vary_saturation | float | 0 | 0..1 | Randomly varies the saturation of each light: chroma scale factor = 1 + VarySaturation * (2r - 1). Default 0, range 0..1. |
| vary_brightness | float | 1 | 0..1 | Randomly varies the brightness of each light: factor = 1 + VaryBrightness * (2r - 1). Default 1, range 0..1. |
| size | float | 0.3 | 0..4 | Overall size of the defocused lights. Clean-room: base radius = Size * 0.15 * min(width, height) pixels. Default 0.3; documented range 0 or greater, clean-room cap 4. |
| rel_height | float | 1 | 0.01..8 | Relative height of the iris shape; values other than 1 turn circles into ellipses (vertical radius = radius * Rel Height). Default 1, range 0.01 or greater; cap 8. |
| vary_size | float | 0.2 | 0..4 | Randomly varies the size of the lights to simulate different distances: factor = max(0.05, 1 + VarySize * (2r - 1)). Default 0.2; cap 4. |
| softness | float | 0.01 | 0.001..1 | Softness of the light sources; higher values give blurrier edges and wider outer halo. Clean-room: edge fade width = clamp(0.5*|Bokeh| + 6*Softness, 0.01, 0.95); outer halo end = 1 + 8*Softness. Default 0.01, range 0.001 or greater; cap 1. |
| lights | int | 30 | 0..128 | Number of lights, evaluated per pixel in a fixed loop. Default 30; documented range 0 or greater, clean-room cap 128 for bounded fuel use. |
| drift_speed | float | 0.2 | 0..16 | Speed at which the lights drift around the screen. Default 0.2; cap 16. |
| drift_distance | float | 0.5 | 0..8 | Maximum distance each light drifts, in frame units (1 = smaller frame dimension); the drift excursion is DriftDistance * 0.5 * signal. Default 0.5; cap 8. |
| drift_size_speed | float | 0.1 | 0..16 | Speed at which the lights change their size. Default 0.1; cap 16. |
| drift_size_distance | float | 0.3 | 0..4 | Maximum relative amount by which each light's size changes (radius factor = max(0.05, 1 + 0.5 * DriftSizeDistance * sin)). Default 0.3; cap 4. |
| drift_smoothness | float | 0.65 | 0..1 | High-frequency variation of each light's drift: 1 = gentle sinusoidal drifting, 0 = jerky per-step random jitter; intermediate values blend both. Default 0.65, range 0..1. |
| shift_speed | vec2 | [0,0] | vec2 | Translation speed of all lights in frame units per second, added as Shift Start + Shift Speed * time. Default [0, 0]. |
| shift_start | vec2 | [0,0] | vec2 | Translation offset of all lights in frame units (1 = smaller frame dimension). Default [0, 0]. |
| use_source_color | float | 0.25 | 0..1 | Scales the lights by a smoothed version of the Source clip (mix from 1 to smoothed source RGB); increase to blend the lights with the background. Default 0.25, range 0..1. |
| smooth_source_color | float | 0.4 | 0..100 | Blur amount applied to the Source clip before scaling the lights; no effect when Use Source Color is 0. Clean-room: Gaussian spacing = SmoothSourceColor * 0.125 * min(width, height) px, fixed 5-tap separable kernel (k=-2..2). Default 0.4; cap 100. |
| shape | enum | "7 sides" | Circle, 3 sides, 4 sides, 5 sides, 6 sides, 7 sides, 8 sides, 9 sides, 10 sides | Shape of the simulated camera iris: Circle or a regular polygon with 3..10 sides. Default 7 sides. |
| roundness | float | 0.3 | -4..4 | Modifies the iris shape (ignored when Shape is Circle): 1 = circle; 0 = flat-sided polygon with Shape sides; below 0 squeezes the sides inward for a star shape (r_shape = r_poly^(1 - 2*Roundness)); above 1 bulges the sides for a flowery shape (r_shape = r_poly^(1/Roundness)). Default 0.3; clean-room cap -4..4. |
| rotate | float | 0 | -3600..3600 | Rotates the iris shape in degrees. Default 0; documented range any, clean-room cap +/-3600. |
| bokeh | float | 0.5 | -4..4 | Softens the outer edge of the iris shape for a softer defocused highlight; negative values darken the centre producing a ring-like defocus. Clean-room: edge fade width includes 0.5*|Bokeh|; negative Bokeh multiplies the profile by smoothstep(0, 0.7*clamp(-Bokeh,0.05,1)+0.05, r). Default 0.5; cap -4..4. |
| lens_noise | float | 0.5 | 0..8 | Adds noise to the iris boundary, dirtying the defocus (values above 1 are more stylistic). Clean-room: boundary radius divided by max(0.05, 1 + LensNoise * (noise2 - 0.5) * 1.5). Default 0.5; cap 8. |
| noise_freq | float | 20 | 0.01..1000 | Frequency of the iris lens noise (noise cells per normalised iris radius * 4). Ignored when Lens Noise is 0. Default 20; cap 1000. |
| noise_freq_rel_x | float | 1 | 0.01..100 | Relative horizontal frequency of the iris noise: increase to stretch it vertically, decrease to stretch it horizontally. Default 1; cap 100. |
| chroma_distort | float | 0.05 | -4..4 | Chromatic aberration growing toward the frame corners: red and blue light profiles use radii scaled by (1 +/- 0.12*ChromaDistort*radial^2). Default 0.05; cap -4..4. |
| color_fringing | float | 0 | -4..4 | Varies the focal size per color channel, producing colored fringes around every light: red/blue radii scaled by (1 +/- 0.25*ColorFringing). Default 0; cap -4..4. |
| flicker_amp | float | 0.2 | 0..8 | Amount of random flickering of the lights (multiplies brightness by max(0, 1 + Amp*(signal - 0.6))). Default 0.2; cap 8. |
| flicker_speed | float | 0.5 | 0..16 | Speed of random flickering. Default 0.5; cap 16. |
| flicker_randomness | float | 0.7 | 0..1 | Variability of the flicker: 0 gives constant small sinusoidal flicker, 1 gives longer steady spells with occasional large spikes (smoothstep-thresholded value noise). Default 0.7, range 0..1. |
| seed | float | 0.123 | 0..10000 | Initialises the deterministic random generator for light position, size and color variation; the same value repeats exactly. Default 0.123. |
| combine | enum | "Screen" | Screen, Add, Lights Only | How the lights are combined with the Source: Screen (prevents overly bright results), Add (lights added to the source), Lights Only (only the lights, no background). Default Screen. |
| affect_alpha | float | 1 | 0..8 | When positive, the maximum RGB light brightness scaled by this value is combined with the Source alpha (screen-style: a + la*(1 - a)); Lights Only uses light alpha only. Default 1; cap 8. |
| blur_matte | float | 0 | 0..100 | Blurs the optional matte input before use. Clean-room: Gaussian spacing = BlurMatte * 0.25 * min(width, height) px, fixed 5-tap separable kernel. Has no effect unless a matte input is supplied. Default 0; cap 100. |
| invert_matte | bool | false | bool | Inverts the matte input (1 - value) so lights are scaled where the matte is black. No effect unless a matte input is supplied. Default off. |
| matte_type | enum | "Luma" | Luma, Color, Alpha | How the optional matte input scales each light at the light centre: Luma uses Rec.709 luminance of straight RGB to scale brightness; Color uses matte RGB to scale light colors per channel; Alpha uses matte alpha to scale brightness. Default Luma. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Input/opacity handling: All Opaque treats the source as opaque and outputs alpha 1; Normal processes alpha normally; As Premult uses stored premultiplied RGB. Default Normal. |

Animatable: floats except `shape`, `invert_matte`, `matte_type` and `opacity`; `shift_speed` / `shift_start` are vec2 channels.

## Inputs

- **matte** (optional, `--effect-input matte=<png>`): scales each light at its centre (Matte Type Luma/Color/Alpha, Blur Matte, Invert Matte).

## Presets

- `classic_bokeh`: Documented Sapphire defaults: 30 warm yellow lights, Size 0.3, 7-sided iris, drifting and flickering, screened over the source.
- `warm_festive`: Dense, larger golden lights with strong drift and hexagonal iris.
- `cool_night`: Sparse small blue lights with soft round iris and stronger random colour variation.
- `anamorphic_cinema`: Squashed elliptical lights with cool tint for a cinematic look.
- `star_ring`: Star-shaped ring bokeh with added lens noise and additive combine.
- `dusty_lens`: Noisy, dirty lens lights with strong chroma distortion and colour fringing.
- `lights_only_overlay`: Isolated lights layer over transparency with stronger opacity.
- `matte_obscured`: Lights scaled by the optional matte at their centres, simulating foreground obscuring (supply --effect-input matte=...).
- `source_tinted`: Strongly tinted by the smoothed source colour so lights blend into the plate.

`matte_obscured` expects `--effect-input matte=<png>`.

## Cost, fuel and limits

- 4 rgba32f helper passes + final shader (5 total): `bk_src_h/v` 5-tap 3-channel Gaussian (copied without tap loops when Use Source Color is 0 or smooth sigma < 0.001), `bk_matte_h/v` 5-tap 4-channel Gaussian (zeros when matte absent, single tap when blur sigma < 0.001). Passes execute unconditionally; the early-outs only skip their tap loops.
- Shader: a fixed loop over `Lights` (0..128) per pixel that first computes deterministic position/drift/size (one hash1 call and arithmetic triangle waves per light) and bounding-box culls; expensive work (iris angle/shape, lens noise, colour variation, flicker noise, matte pass samples, source tint) runs only for lights whose bounding box covers the pixel. Cost therefore scales with Lights and light size; the defaults (30 lights, Size 0.3) keep coverage sparse. Reduce Lights or Size on large frames if the host fuel budget is exhausted.
- **Verified fuel limits (NinoCut 1.8.0, 200M + 1024 fuel/pixel)**: all 10 renders (default + 9 presets) pass at 64x64 (fuel budget 204,194,304; default/classic_bokeh also verified at 80x80, budget 206,553,600). Default/classic_bokeh measured fuel exhaustion at 96x96 (budget 209,437,184); warm_festive and matte_obscured measured exhaustion at 128x128 (budget 216,777,216). Presets with more/larger lights need proportionally more fuel.
- Clean-room approximations: light placement/drift/flicker waveforms, exact iris radial formulas for Roundness, Bokeh profile and Softness halo, Lens Noise perturbation, radial chroma-distort/fringing approximation, matte-centre sampling, source-tint blur sigma and profile normalisation are explicit clean-room definitions, not Boris FX internals. The per-pixel loop is deterministic (no per-frame jitter). Mocha/tracking, preset browser, Size widget and host UI are not implemented. Output is RGBA8 premultiplied at source dimensions.