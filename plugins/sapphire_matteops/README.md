# MatteOps

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_matteops` (clean-room remake of Boris FX Sapphire 2027 MatteOps, Composite category). Primary source: public Sapphire documentation (`https://borisfx.com/documentation/sapphire/ae/matteops/`).

MatteOps modifies the alpha matte of the Source input by expanding, contracting, or adding noise to its edges; useful for cleaning up chroma-key mattes and removing spill along edges. It extracts a monochrome matte from the source, filters and re-thresholds it (Shrink-Grow, Edge Softness, Filter, Post Blur), optionally perturbs the edge band with seeded multi-octave noise, and outputs the matte alone or combined with the source RGB.

## Inputs

None beyond the implicit `source` (RGBA8 premultiplied). The matte is extracted from the source itself via `matte_use`.

## Parameters

| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| `shrink_grow` | float | 0 | -64..64 px | Grow (positive) or shrink (negative) the matte edge in approximate pixels. |
| `edge_softness` | float | 1 | 0.01..64 px | Softness of the resulting edge ramp in approximate pixels. |
| `post_blur` | float | 0 | 0..64 px | Gaussian sigma applied to the remapped matte (alternative edge softening). |
| `filter` | enum | Triangle | Box, Triangle, Gauss | Filter used by the shrink/grow process. |
| `matte_use` | enum | Alpha | Luma, Alpha | Alpha = source alpha; Luma = Rec.709 luminance of straight (unpremultiplied) source RGB. |
| `invert_matte` | bool | false | | Invert the extracted matte. |
| `soft_borders` | bool | false | | On = transparent borders (outside samples read matte 0); off = clamp edge samples. |
| `output` | enum | RGBA | Matte, RGBA, RGBA Premult, Matte Premult | Output format (see below). |
| `noise_amplitude` | float | 0 | 0..4 | Strength of edge noise added to the matte; 0 disables noise. |
| `noise_width` | float | 0.0224 | 0..4 (x short side) | Gaussian sigma of the edge-band coverage blur = value * min(width, height) px. |
| `frequency` | float | 100 | 0.1..1000 (cells/short side) | Noise frequency; higher = finer grain. |
| `frequency_rel_x` | float | 1 | 0.01..16 | Relative horizontal frequency (>1 stretches noise vertically). |
| `octaves` | int | 1 | 1..10 | Summed noise layers (each doubles frequency, halves amplitude); fbm2 evaluates at most 8. |
| `seed` | float | 0.23 | 0..1000 | Noise seed. |
| `noise_shift` | vec2 | [0, 0] | clamped -1024..1024 px in shader | Horizontal/vertical translation of the noise texture. |
| `jitter_frames` | int | 1 | 0..100 | 0 = static noise, 1 = new every frame, n = new every n frames (time index = floor(frame / n)). |

Documented defaults are kept: Shrink-Grow 0, Edge Softness 1, Post Blur 0, Filter Triangle, Matte Use Alpha, Invert Matte off, Soft Borders off, Output RGBA, Noise Amplitude 0, Noise Width 0.0224, Frequency 100, Frequency Rel X 1, Octaves 1, Seed 0.23, Noise Shift [0 0], Jitter Frames 1. Sapphire documents Shrink-Grow, Edge Softness, Post Blur, Octaves (1..10), Frequency (0.1+) and Seed (0+) as "any"/unbounded; NinoCut applies the caps listed above.

## Clean-room algorithm

### 1. Matte extraction

- At pixel (x, y): **Alpha** uses source alpha. **Luma** uses Rec.709 luma of straight color: `(0.2126*r + 0.7152*g + 0.0722*b) / a` from stored premultiplied RGB, clamped 0..1 (0 when alpha is 0). `invert_matte` replaces the value by `1 - m`.
- With `soft_borders` on, any tap outside `[0, width-1]` x `[0, height-1]` contributes matte 0 (transparent) but keeps its kernel weight; out-of-frame values are not inverted so transparent borders stay transparent. With it off, input sampling clamps to the frame edge pixels.

### 2. Shrink/Grow filter (passes 1-2: `mt_blur_h`, `mt_blur_v`)

Effective sigma `s = max(0.35, |shrink_grow| + 0.75 * edge_softness)` px; 5 taps per axis with filter weights and tap spacing chosen so every filter has standard deviation s:

| Filter | Weights k=-2..2 | Tap spacing | Weight sum |
| --- | --- | --- | --- |
| Box | 1, 1, 1, 1, 1 | 0.707107 * s | 5 |
| Triangle | 1, 2, 3, 2, 1 | 0.866025 * s | 9 |
| Gauss | exp(-0.5k^2) | s | 2.5066... |

The horizontal pass filters the extracted matte; the vertical pass filters the horizontal pass (bilinear pass sampling). Result: blurred matte `B`.

### 3. Shifted threshold and Edge Softness (pass 3: `mt_post_h`)

For an edge blurred by a kernel of std s, thresholding at level t moves the edge by `-sqrt(2*pi)*s*(t - 0.5)`. To grow by G pixels, use `t = clamp(0.5 - G / (sqrt(2*pi) * s), 0.02, 0.98)`, and a ramp width in matte units `w = edge_softness / (sqrt(2*pi) * s)` so the output ramp spans about `edge_softness` pixels:
`M1 = clamp((B - t) / w + 0.5, 0, 1)`.
The same pass then applies the horizontal half of Post Blur (if `post_blur > 0`): 5-tap Gaussian weights `exp(-0.5k^2)`, taps at `k * post_blur` sampling B and remapping each tap through the same formula.

### 4. Post Blur (pass 4: `mt_post_v`)

Vertical 5-tap Gaussian of pass 3 with sigma = `clamp(post_blur, 0, 64)` px; when `post_blur <= 0.0001` it copies M1 (single read), otherwise the result is the final matte `M` before noise.

### 5. Edge-band noise (passes 5-6 + shader)

- Passes 5-6 (`mt_band_h`, `mt_band_v`) Gaussian-blur the final matte with sigma = `noise_width * min(width, height)` px when `noise_amplitude > 0.0001` and `noise_width > 0`; otherwise they early-out to 0.
- Shader: `Bw = blurred matte`, edge band `band = clamp(4*Bw*(1 - Bw), 0, 1)` (1 on the matte edge, 0 in flat interior/exterior). If amplitude and width are non-zero and band > 0.0001:
  - `tf = jitter_frames >= 1 ? floor(frame / jitter_frames) : 0`
  - `qx = (x + shift_x) * frequency * frequency_rel_x / min(width,height) + seed * 13.7 + tf * 5.31`
  - `qy = (y + shift_y) * frequency / min(width,height) + seed * 7.3 + tf * 3.17`
  - `nv = 2 * fbm2(qx, qy, seed + tf * 3.17, octaves) - 1` in -1..1 (DSL built-in smooth value-noise fbm, octaves clamped by the built-in to 1..8)
  - `M_noisy = clamp(M + noise_amplitude * band * nv, 0, 1)`.

### 6. Output formats

| Output | R,G,B | Alpha |
| --- | --- | --- |
| `Matte` | processed matte (grayscale) | 1 (opaque) |
| `RGBA` (default) | source RGB passed through unchanged | processed matte |
| `RGBA Premult` | source RGB multiplied by the processed matte | processed matte |
| `Matte Premult` | processed matte | processed matte |

RGBA8 output clamped 0..1, same dimensions.

## Clean-room approximations and limitations

- Boris FX does not document internal algorithms. Explicit NinoCut definitions: 5-tap filters normalized to effective sigma s = max(0.35, |G| + 0.75*EdgeSoftness), threshold-shift grow/shrink with the Gaussian-step approximation (accurate near straight edges; curvature and thin features deviate), linear Edge Softness ramp, Post Blur as 5-tap Gaussian, edge band `4*Bw*(1-Bw)` from a Gaussian-blurred final matte, noise built from the DSL `fbm2` value-noise (octaves 9-10 behave like 8), and the shifts/frequency normalization above.
- Supported shrink/grow range is capped at +/-64 px and blur widths at 64 px; wide 5-tap kernels can show mild banding/ghosting compared with dense kernels.
- "Matte" output is interpreted as opaque grayscale (RGB = matte, alpha 1); "Matte Premult" as matte on all channels.
- Mocha/tracking and host preset UI are not included.

## Limits and fuel

- Output RGBA8, same dimensions. 6 named passes + shader = 7 passes (max allowed).
- Cost: passes 1-2 always run (5 taps x 4 source channel loads horizontally, 5 pass loads vertically). Passes 3-4 cost 5 reads/axis only when Post Blur > 0, else single reads. Passes 5-6 and the fbm noise early-out completely when Noise Amplitude = 0 or Noise Width = 0 (default). Constant arithmetic elsewhere.

## Presets

| Preset | Description |
| --- | --- |
| `default_cleanup` | Documented defaults. |
| `grow_3px` | Shrink-Grow 3, Edge Softness 1.5, output RGBA Premult. |
| `shrink_3px` | Shrink-Grow -3, Edge Softness 1.5, output RGBA Premult. |
| `soft_choke` | Shrink-Grow -1, Edge Softness 4, Gauss, Post Blur 2. |
| `hairy_edges` | Shrink-Grow 1.5, Edge Softness 1.2, noise 0.35 / width 0.03 / freq 120 / rel X 1.5 / 3 octaves, RGBA Premult. |
| `matte_only_grow` | Output Matte, Shrink-Grow 2, Edge Softness 1. |
| `alpha_only_luma` | Matte Use Luma, Edge Softness 2, Soft Borders on, noise 0.15 every 2 frames, RGBA. |

## Build

`Build.exe --dir . --check --json` then `Build.exe --dir . --out <path>/plugin.wasm --no-package --json` (SDK 1.8.0).
