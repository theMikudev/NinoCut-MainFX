# MatteOpsComp

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_matteopscomp` (clean-room remake of Boris FX Sapphire 2027 MatteOpsComp, Composite category). Primary source: public Sapphire documentation (`https://borisfx.com/documentation/sapphire/ae/matteopscomp/`).

MatteOpsComp expands, contracts, or adds noise to the Foreground alpha channel's edges, then uses the result to composite the Foreground over the Background. This helps remove blue or green chroma-key spill by choking the matte while keeping a clean premultiplied composite. It shares the matte-processing pipeline of the MatteOps port and adds the optional Background composite.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | Foreground | yes | Current layer, RGBA8 premultiplied; also the matte source when no `matte` input is supplied. |
| `background` | background | no | Background clip composited under the processed Foreground. RGBA8 premultiplied, sampled 1:1 at `(x, y)` (bilinear, clamp wrap); omitted = transparent black (zeros). |
| `matte` | matte | no | Matte clip to process instead of extracting the matte from the Foreground. Converted per `matte_use` and optionally inverted; assumed anti-aliased but hard-edged. Pass with `--effect-input matte=<file>`. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `shrink_grow` | float | 0 | -64..64 px | Grow (positive) or shrink (negative) the matte edge in approximate pixels. |
| `edge_softness` | float | 1 | 0.01..64 px | Softness of the resulting edge ramp in approximate pixels. |
| `post_blur` | float | 0 | 0..64 px | Gaussian sigma applied to the remapped matte. |
| `filter` | enum | Triangle | Box, Triangle, Gauss | Filter used by the shrink/grow process. |
| `matte_use` | enum | Alpha | Luma, Alpha | Alpha = alpha channel; Luma = Rec.709 luma of straight (unpremultiplied) RGB. Applied to Matte input if supplied, else Foreground. |
| `invert_matte` | bool | false | | Invert the extracted matte. |
| `soft_borders` | bool | false | | On = transparent borders (outside samples read matte 0); off = clamp edge samples. |
| `noise_amplitude` | float | 0 | 0..4 | Strength of edge noise added to the matte; 0 disables noise. |
| `noise_width` | float | 0.0224 | 0..4 (x short side) | Gaussian sigma of the edge-band coverage blur = value * min(width, height) px. |
| `frequency` | float | 100 | 0.1..1000 (cells/short side) | Noise frequency; higher = finer grain. |
| `frequency_rel_x` | float | 1 | 0.01..16 | Relative horizontal frequency (>1 stretches noise vertically). |
| `octaves` | int | 1 | 1..10 | Summed noise layers (each doubles frequency, halves amplitude); fbm2 evaluates at most 8. |
| `seed` | float | 0.23 | 0..1000 | Noise seed. |
| `noise_shift` | vec2 | [0, 0] | clamped -1024..1024 px in shader | Horizontal/vertical translation of the noise texture. |
| `jitter_frames` | int | 1 | 0..100 | 0 = static noise, 1 = new every frame, n = new every n frames (floor(frame / n)). |

Documented defaults are kept (Shrink-Grow 0, Edge Softness 1, Post Blur 0, Filter Triangle, Matte Use Alpha, Invert Matte off, Soft Borders off, Noise Amplitude 0, Noise Width 0.0224, Frequency 100, Frequency Rel X 1, Octaves 1, Seed 0.23, Noise Shift [0 0], Jitter Frames 1). Practical caps replace Sapphire's "any"/"0 or greater" ranges as listed.

## Clean-room algorithm

### 1. Raw matte and matte extraction (pass `mc_blur_h`)

- Source of the raw matte: the optional `matte` input when available, otherwise the Foreground (`source`). At each tap, **Alpha** uses that clip's alpha channel; **Luma** uses Rec.709 luma of its straight color, `(0.2126r + 0.7152g + 0.0722b) / a` from premultiplied stored RGB (0 when alpha is 0), clamped 0..1. `invert_matte` replaces it by `1 - m`.
- `soft_borders` on: taps outside `[0, width-1]` x `[0, height-1]` contribute matte 0 (transparent, not inverted) with full kernel weight. Off: sampling clamps to the frame edge pixels.

### 2. Shrink/Grow filter (passes `mc_blur_h`, `mc_blur_v`)

Effective sigma `s = max(0.35, |shrink_grow| + 0.75 * edge_softness)` px. Five taps per axis; weights and spacing are normalized so every filter has standard deviation s:

| Filter | Weights k=-2..2 | Tap spacing | Sum |
| --- | --- | --- | --- |
| Box | 1, 1, 1, 1, 1 | 0.707107 * s | 5 |
| Triangle | 1, 2, 3, 2, 1 | 0.866025 * s | 9 |
| Gauss | exp(-0.5k^2) | s | 2.5066... |

Result: blurred matte `B` (vertical pass samples the horizontal pass bilinearly).

### 3. Shifted threshold / Edge Softness (pass `mc_post_h`)

`t = clamp(0.5 - shrink_grow / (sqrt(2*pi) * s), 0.02, 0.98)` and `w = edge_softness / (sqrt(2*pi) * s)`; `M1 = clamp((B - t) / w + 0.5, 0, 1)`. For a step edge blurred by std s, thresholding at t shifts the edge by about `-sqrt(2*pi)*s*(t-0.5)` pixels, i.e. `shrink_grow` px, and the ramp spans about `edge_softness` px. When `post_blur > 0`, this pass also applies the horizontal half of Post Blur (5-tap Gaussian `exp(-0.5k^2)`, taps at `k * post_blur`, each tap remapped through the same formula).

### 4. Post Blur (pass `mc_post_v`)

Vertical 5-tap Gaussian with sigma = `post_blur` px; copies M1 through a single read when `post_blur <= 0.0001`. Output is the final matte `M` before noise.

### 5. Edge-band noise (passes `mc_band_h`, `mc_band_v` + shader)

- Passes blur the final matte with sigma = `noise_width * min(width, height)` px when `noise_amplitude > 0.0001` and `noise_width > 0`, else early-out to 0.
- Shader: `Bw = blurred matte`, `band = clamp(4*Bw*(1 - Bw), 0, 1)`. If amplitude and width are non-zero and band > 0.0001:
  - `tf = jitter_frames >= 1 ? floor(frame / jitter_frames) : 0`
  - `qx = (x + shift_x) * frequency * frequency_rel_x / min(width,height) + seed * 13.7 + tf * 5.31`
  - `qy = (y + shift_y) * frequency / min(width,height) + seed * 7.3 + tf * 3.17`
  - `nv = 2 * fbm2(qx, qy, seed + tf * 3.17, octaves) - 1`
  - `M_final = clamp(M + noise_amplitude * band * nv, 0, 1)`.

### 6. Composite (shader)

- Foreground straight color: stored RGB / source alpha (0 when source alpha is 0), clamped 0..1. The optional Matte input only drives the matte being processed; Foreground premultiplication always uses the Foreground's own source alpha.
- Background: stored premultiplied RGBA from the optional `background` input (zeros and skipped sampling when absent).
- Output (premultiplied): `rgb = clamp(Fg_straight * M_final + Bg_rgb * (1 - M_final))`; `a = M_final + Bg_a * (1 - M_final)`. RGBA8, clamped, same dimensions.

## Clean-room approximations and limitations

- Boris FX does not document internal algorithms. Explicit NinoCut definitions: 5-tap filters normalized to sigma `s = max(0.35, |G| + 0.75*EdgeSoftness)`, threshold-shift growth based on the Gaussian step approximation (accurate near straight edges; curvature/thin structures deviate), linear Edge Softness ramp, 5-tap Post Blur, edge band `4*Bw*(1-Bw)` from a Gaussian-blurred final matte, and `fbm2` value-noise (octaves 9-10 behave like 8; deterministic per frame/jitter index).
- Supported range is capped at +/-64 px for Shrink-Grow / Post Blur and 64 px for Edge Softness; sparse 5-tap kernels may show mild ghosting at very large widths.
- When a separate Matte is supplied, the Foreground RGB is still unpremultiplied by its own source alpha before being re-premultiplied by the processed matte; the matte is assumed anti-aliased with fairly hard edges as documented by Sapphire.
- Mocha/tracking and host preset UI are not included.

## Limits and fuel

- Output RGBA8 premultiplied, same dimensions. 6 named passes + shader = 7 passes (maximum allowed).
- Cost: passes 1-2 always run (horizontal 5 taps, each up to 8 channel loads for Matte + Foreground selection, vertical 5 pass loads). Passes 3-4 cost 5 reads/axis only when Post Blur > 0, else single reads. Passes 5-6 and the fbm noise early-out when Noise Amplitude = 0 or Noise Width = 0, which is the default. Background sampling is skipped when no background input is passed.

## Presets

| Preset | Description |
| --- | --- |
| `clean_key_comp` | Documented defaults. |
| `expand_edges` | Shrink-Grow 2.5, Edge Softness 1.5. |
| `contract_edges` | Shrink-Grow -2.5, Edge Softness 1.5. |
| `soft_post_blur` | Post Blur 2, Edge Softness 2, Gauss filter. |
| `hairy_key_comp` | Shrink-Grow 1, noise amplitude 0.3, width 0.03, frequency 140, rel X 1.5, 3 octaves, jitter 1. |
| `luma_matte_grow` | Matte Use Luma, Shrink-Grow 1.5, Edge Softness 1.2, Soft Borders on. |

## Build

`Build.exe --dir . --check --json` then `Build.exe --dir . --out <path>/plugin.wasm --no-package --json` (SDK 1.8.0).
