# Grain

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_grain` (catalog `fx-sapphire-grain`, vendor Boris FX Sapphire 2027, category Film Effects & Grain, plug-in id S_Grain). Built only from the public Boris FX documentation summary and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions.

## Behaviour

Grain adds monochrome and/or colour grain to the source clip, with independent amplitude and frequency controls for colour grain (per RGB channel) and black-and-white grain.

### Noise model (clean-room)

- **Value noise**: `gr_vn(ux, uy, ox, oy)` bilinearly interpolates four corner `hash2` values in `[0,1)` with smoothstep weights.
- **Colour grain**: octave `i = 0..octs-1` (`octs = clamp(round(Color Octaves), 1, 6)`; documented range 1..10 is clean-room capped at 6 for fuel) uses frequency `Color Frequency * RelFreq_c * 2^i` and amplitude `0.5^i`. Cell size in pixels = `max(0.125, min(width, height) / frequency)`, so increasing frequency makes grain finer and decreasing makes it coarser. Each channel uses its own offset coordinates (R 11.1/5.3, G 31.7/13.9, B 67.3/41.3 plus octave seed offsets). Octaves are averaged by the total amplitude weight, giving `n_c` in [0,1); signed colour grain = `(2*n_c - 1) * Color Amplitude * Color Scale_c`.
- **Black-and-white grain**: the same octave stack on a single scalar field at `Bw Frequency * 2^j`, `bw = (2*n_bw - 1) * Bw Amplitude`, added equally to R, G and B. It is not multiplied by Color Scale.
- **Seed**: base offsets derive from `Seed * 53 + 3`.
- **Jitter Frames**: `jit = round(Jitter Frames)` clamped 0..1000. Slice = `floor(frame / jit)` when `jit >= 1`, else 0. `jit = 0` freezes the texture for all frames; `jit = 1` changes it every frame; `jit = 2` every other frame. The slice shifts both noise offsets (no hard cuts inside the value-noise lattice).
- **Application**: grain deltas are added to straight source RGB (unpremultiplied by alpha, clamped 0..1), clamped, then re-premultiplied by the unchanged source alpha. Fully transparent pixels stay 0.

### Mask

Optional `mask` input, active only when NinoCut `use_mask` is on and the input is supplied: **Mask Use** Luma = Rec.709 luminance of straight mask RGB, Alpha = mask alpha; **Blur Mask** fixed normalized 5-tap separable Gaussian at offsets `k*sigma` px; **Invert Mask** flips the matte; output = `mix(Source, GrainResult, matte)` (white = grain result).

### Neutral early-out

Color Amplitude <= 0.00001 and Bw Amplitude <= 0.00001: exact identity (source unchanged).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| color_scale | color | [1,1,1] | -4..4 per channel | Scales the colour grain per channel (positive and negative values). |
| color_amplitude | float | 0.1 | 0..4 | Amplitude of colour grain; documented 0 or greater, capped at 4. |
| color_frequency | float | 100 | 0.1..1000 | Colour grain frequency; higher = finer. Documented 0.1 or greater, capped at 1000. |
| red_freq | float | 1 | 0.01..16 | Relative red channel grain frequency. |
| green_freq | float | 1 | 0.01..16 | Relative green channel grain frequency. |
| blue_freq | float | 1 | 0.01..16 | Relative blue channel grain frequency. |
| color_octaves | int | 1 | 1..10 (effective cap 6) | Colour grain octave count; each octave doubles frequency and halves amplitude. |
| bw_amplitude | float | 0 | 0..4 | Black-and-white grain amplitude added equally to RGB. |
| bw_frequency | float | 100 | 0.1..1000 | Black-and-white grain frequency. |
| bw_octaves | int | 1 | 1..10 (effective cap 6) | Black-and-white grain octave count. |
| seed | float | 0.123 | 0..10000 | Deterministic seed. |
| jitter_frames | int | 1 | 0..1000 | Hold pattern for N frames; 0 = frozen. |
| use_mask | bool | false | bool | NinoCut integration toggle for the optional mask input. |
| mask_use | enum | "Luma" | Luma, Alpha | Mask channel selection. |
| blur_mask | float | 0.05 | 0..100 px | Gaussian sigma of the fixed 5-tap separable mask blur. |
| invert_mask | bool | false | bool | Invert the matte. |

## Inputs

- **mask** (optional, role matte, `--effect-input mask=<png>`): result/source blend matte, active only when `use_mask` is on.

## Presets

- `documented_defaults`: colour grain 0.1 at frequency 100, 1 octave, BW off, seed 0.123, Jitter Frames 1.
- `color_bw_mix`: 0.2 colour + 0.15 BW, seed 0.456.
- `coarse_16mm`: 3-octave colour and BW grain at frequencies 35 / 28.
- `fine_mono`: BW-only fine grain (0.2 at frequency 160).
- `frozen_35mm`: frozen (Jitter Frames 0) 0.15 colour grain at frequency 140 with warm scale [1.1, 1, 1.25].
- `heavy_chroma_pulldown`: 0.4 colour grain, 2 octaves, frequency 60, held 5 frames, Red/Green/Blue rel freqs 1.4/1/0.8.
- `masked_color_grain`: 0.25 colour grain through a Blur Mask 2 matte (needs mask input).

## Cost, fuel and limits

- 3 rgba32f mask passes + final shader (4 pass units). Mask passes exit without sampling when no mask is active; with an active mask at most 1 + 5 + 5 scalar taps per pixel.
- Final shader: colour grain uses `4 * 3 = 12 hash2` calls per octave and BW grain uses `4` hash2 calls per octave. Defaults (1 + 0 octaves) cost 12 hash2 per pixel; worst case (6 colour + 6 BW octaves, capped) costs 96 hash2 per pixel plus arithmetic, one scalar mask read only when active, and no noise2/noise3 builtins or source resampling.
- Loop bounds are fixed at <= 6 iterations per stack; the octave loops are skipped entirely when the corresponding amplitude is 0. At very large frames with high octave counts the per-pixel hash count may approach the host fuel budget (200M + 1024 fuel/pixel, 2B cap); prefer <= 3 octaves at 1080p and keep mask blur loops in mind. Fuel was not measured by CLI renders in the clean-room authoring pass.
- Clean-room approximations: the hash value-noise basis, pixel-cell mapping `minDim / frequency`, amplitude-halving normalisation, slice-offset jitter, 6-octave fuel cap and fixed 5-tap matte blur are explicit definitions, not Boris FX internals. Mocha/tracking, preset browser and host widgets are not implemented. Output is premultiplied RGBA8 at source dimensions.
