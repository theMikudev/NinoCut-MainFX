# Sharpen

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_sharpen` — a clean-room, 1:1-control remake of the documented **Boris FX Sapphire 2027 `S_Sharpen`** effect (catalog `fx-sapphire-sharpen`, category Blur+Sharpen). Implemented only from public research notes and the official Sapphire documentation; no Boris FX source code, binaries, or presets were used.

## Behavior

Amplifies high-frequency content in the source clip, such as edges and details. **Sharpen Width** scales the size of the sharpening kernel (increase to sharpen softer/broader edges, decrease to sharpen only the sharpest edges), **Sharpen Amp** controls the amount of sharpening, and the four **Scale ... Details** controls weight tiny, small, medium and large detail bands. **Edge Threshold** protects strong edges: edges stronger than the threshold are not sharpened (raising it sharpens more edges but can produce dark bands around objects). Best quality uses a multi-band luminance pyramid with a single-scale chroma detail; Fast quality is a classic 3x3 cross sharpen. Inputs: Source and the optional Matte.

### Research basis (what the official docs specify)

- Purpose and mechanism: amplifies high frequencies (edges/details); larger Sharpen Width reaches mid-range frequencies; Sharpen Amp sets the amount of sharpening.
- Inputs: **Source** (current layer) and **Matte** (default None; white areas use the result, black areas use the Source).
- Documented controls and defaults: Quality (Best, Fast; default Best), Sharpen Amp (1, any), Edge Threshold (0.15, >=0; 0.05..0.3 recommended for SDR), Small Detail Size (0.01, >=0), Scale Tiny Details (3), Scale Small Details (1.5), Scale Medium Details (1), Scale Large Details (2), Sharpen Width (0.112, >=0), Sharpen Luma (1), Sharpen Chroma (1), Sharpen Red/Green/Blue (1, any), Opacity (Normal/All Opaque/As Premult, default Normal), Mask Use (Luma/Alpha, default Luma), Blur Mask (0.05, >=0), Invert Mask (off). The official docs also list host-only Load/Save Preset, the Mocha mask/tracking group and the Show Small Detail Size widget; these are not image operations and are not implemented.
- Band size relations: tiny details are about half the size of small details, medium details about twice, large details about four times.
- Opacity modes: All Opaque treats the input as fully opaque and outputs alpha 1; Normal processes straight opacity; As Premult treats the input as premultiplied and returns premultiplied output. Shared Sapphire alpha notes list Sharpen under effects whose alpha is copied unchanged from the first input.
- Internal formulas are not documented; everything below marked "clean-room" was chosen for this plugin and is exact for it (not pixel-identical to Sapphire).

### Clean-room formulas (exact for this plugin)

Let `fw = max(width, 1)` (frame width in pixels), `sd = clamp(small_detail_size, 0, 0.25)`, `sw = clamp(sharpen_width, 0, 1)`, and `S = max(sd * (sw / 0.112) * fw, 0.05)` pixels. Sizes are treated as fractions of frame width (Sapphire width-style normalized units), the only reading under which the documented defaults 0.01 / 0.112 are meaningful; at defaults S = 1% of frame width and Sharpen Width acts as a relative scale normalized to 0.112.

**Color model.** With premultiplied RGBA input (P, a) and opacity mode m: for Normal, straight RGB = `P / a` (0 when a = 0); for All Opaque and As Premult, the RGB values are processed directly. Luma `Y = 0.2126*R + 0.7152*G + 0.0722*B` (Rec.709); chroma `Cr = R - Y`, `Cb = B - Y`, `Cg = G - Y = -(0.2126*Cr + 0.0722*Cb) / 0.7152`.

**Best quality — luma detail pyramid.** Four band sigmas: tiny `0.5*S`, small `S`, medium `2*S`, large `4*S`. Each blurred luma `B` is a 5-tap diagonal-cross Gaussian approximation with `d = 1.585*sigma` and weights center `w0 = 0.6019756` plus four diagonal taps at (±d, ±d) with `wd = 0.0995061` (`w0 + 4*wd = 1`, per-axis variance = sigma²). Band details are octave differences: `d_tiny = Y - B_tiny`, `d_small = B_tiny - B_small`, `d_medium = B_small - B_medium`, `d_large = B_medium - B_large`. Weighted luma detail: `D_Y = (st*d_tiny + ss*d_small + sm*d_medium + sl*d_large) / 7.5`; the fixed divisor 7.5 is the sum of the documented default scales (3 + 1.5 + 1 + 2), a clean-room calibration so the documented defaults give unity gain on a full-band edge while the four Scale parameters stay independent linear band weights. Edge strength: `E = |Y - B_large| = |d_tiny + d_small + d_medium + d_large|`.

**Chrominance detail.** Single-scale cross difference at radius `cs = clamp(S, 0.5, 16)` px: `D_Cr = Cr - mean4(Cr at x±cs, y±cs)`, `D_Cb = Cb - mean4(Cb)`, `D_Cg = -(0.2126*D_Cr + 0.0722*D_Cb) / 0.7152`.

**Fast quality.** Classic 3x3 cross Laplacian on straight channels using the four 1-pixel neighbors: `L_c = C - 0.25*(C_left + C_right + C_up + C_down)`; `D_Y = luma(L_R, L_G, L_B)`, `D_Cc = L_c - D_Y`, `E = |D_Y|`.

**Edge gate.** `gate = (thr <= 0) ? 0 : 1 - smoothstep(0.85*thr, 1.15*thr, E)` with `thr = clamp(edge_threshold, 0, 2)`. Edges at or below 0.85*thr are sharpened fully; the weight rolls off smoothly around the threshold to zero at 1.15*thr. Raising Edge Threshold therefore sharpens more edges (including strong ones, which can add dark bands around objects); Edge Threshold 0 disables sharpening.

**Channel combination.** `delta_c = gate * clamp(sharpen_amp, -10, 10) * (clamp(sharpen_luma, 0, 4) * D_Y + clamp(sharpen_chroma, 0, 4) * D_Cc) * w_c`, where `w_R = clamp(sharpen_red, -4, 4)`, `w_G = clamp(sharpen_green, -4, 4)`, `w_B = clamp(sharpen_blue, -4, 4)`; `out_c = C + delta_c`. With defaults (all channel weights 1) this is `C + gate * amp * (Sharpen Luma * D_Y + Sharpen Chroma * D_Cc)`. The official documentation repeats "red channel" for Sharpen Green and Sharpen Blue; here they are interpreted as the green and blue channels, and as total per-channel sharpening multipliers.

**Opacity output.** Clamp processed RGB to 0..1. Normal: output RGB = processed * a, alpha = a. All Opaque: output RGB = processed, alpha = 1. As Premult: output RGB = processed, alpha = a.

**Matte.** NinoCut adaptation: `use_matte` (default false) enables the optional matte input; this is needed because an omitted optional input samples as black, which under the documented white=result/black=source rule would otherwise always select the source. Mask value: Mask Use = Luma takes the Rec.709 luminance of the premultiplied matte RGB (equal to straight luma × matte alpha); Alpha takes the matte alpha. `blur_mask` blurs the mask with the same 5-tap diagonal-cross Gaussian at sigma = `clamp(blur_mask, 0, 2) * fw` pixels (skipped when sigma <= 0.02 px); `invert_mask` computes 1 - mask. Final output = `mix(source_premultiplied, effect_premultiplied, mask)`, alpha included.

### Defaults (documented Sapphire defaults)

Quality Best, Sharpen Amp 1, Edge Threshold 0.15, Small Detail Size 0.01, Scale Tiny 3, Scale Small 1.5, Scale Medium 1, Scale Large 2, Sharpen Width 0.112, Sharpen Luma 1, Sharpen Chroma 1, Sharpen Red/Green/Blue 1, Opacity Normal, Mask Use Luma, Blur Mask 0.05, Invert Mask off, Use Matte off (NinoCut addition).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| quality | enum | "Best" | Best, Fast | Sharpen filter quality. Best: multi-band detail sharpening; Fast: classic 3x3 cross Laplacian. |
| sharpen_amp | float | 1 | -10..10 (x) | Amount of sharpening (documented range "any"; clamped -10..10). |
| edge_threshold | float | 0.15 | 0..2 | Edges stronger than this are faded out of the sharpening; 0.05..0.3 for SDR; 0 disables sharpening. |
| small_detail_size | float | 0.01 | 0..0.25 (width frac) | Base size of small details as a fraction of frame width; tiny 0.5x, medium 2x, large 4x. |
| scale_tiny_details | float | 3 | 0..8 (x) | Weight of the tiny detail band. |
| scale_small_details | float | 1.5 | 0..8 (x) | Weight of the small detail band. |
| scale_medium_details | float | 1 | 0..8 (x) | Weight of the medium detail band. |
| scale_large_details | float | 2 | 0..8 (x) | Weight of the large detail band. |
| sharpen_width | float | 0.112 | 0..1 (width frac) | Scales all detail band radii relative to 0.112; increase for softer/broader edges. |
| sharpen_luma | float | 1 | 0..4 (x) | Relative luminance sharpening. |
| sharpen_chroma | float | 1 | 0..4 (x) | Relative chroma sharpening. |
| sharpen_red | float | 1 | -4..4 (x) | Red-channel multiplier on the total sharpening delta (documented range "any"). |
| sharpen_green | float | 1 | -4..4 (x) | Green-channel multiplier (docs repeat "red"; interpreted as green). |
| sharpen_blue | float | 1 | -4..4 (x) | Blue-channel multiplier (docs repeat "red"; interpreted as blue). |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity/alpha handling. |
| use_matte | bool | false | bool | NinoCut adaptation: enable the optional matte input (off because omitted inputs read black). |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte input forms the mask. |
| blur_mask | float | 0.05 | 0..2 (width frac) | Gaussian sigma blur of the matte as a fraction of frame width. |
| invert_mask | bool | false | bool | Invert the matte mask. |

### Inputs

- `source` (implicit, RGBA8 premultiplied): the clip to sharpen.
- `matte` (optional, role matte, RGBA8): white areas use the result, black areas keep the source. Only read when `use_matte` is on. When omitted it samples as black (0), so keep `use_matte` off unless a matte is supplied: `--effect-input matte=<path>`.

## Alpha

Input is premultiplied RGBA8. Normal mode unpremultiplies straight RGB, processes it, clamps to 0..1 and re-premultiplies by the original alpha; alpha is unchanged. All Opaque ignores input alpha, processes RGB directly and writes alpha 1. As Premult processes the premultiplied RGB directly and keeps input alpha. With Use Matte on, the final result is interpolated between the premultiplied source and the premultiplied effect output by the (optionally blurred/inverted) matte mask, alpha included.

## Performance, caps and approximations

- 3 internal passes + final shader = 4 of the allowed 8 passes/shader; rgba32f internal buffers; 0 loops, all capped closed-form taps.
- Best quality: pass `sp_blur4` performs 4 bands × 5 taps = 20 bilinear pass taps per pixel; the final shader adds 4 same-pixel pass reads and 4 chroma-neighbour taps (2 pass reads each) = 8 reads, plus up to 5 mask taps only when Use Matte is on with Blur Mask > 0. Fast quality skips `sp_blur4` entirely and uses 4 bilinear input taps in the final shader. Typical per-pixel bilinear taps: ~24 (Best, no matte), ~4 (Fast).
- Everything is deterministic and per-frame (no temporal state). Fuel stays well inside the 200M/frame host budget at 64x64 for every preset and default.
- Clean-room approximations vs. Sapphire: 5-tap diagonal-cross Gaussian instead of an exact multi-tap Gaussian; Fast is a 4-neighbour cross Laplacian; chroma detail is single-scale at the small-detail radius (capped at 16 px) rather than four bands; the edge gate is a soft knee around the threshold rather than a hard cutoff; Sharpen Width scales band radii relative to 0.112; Small Detail Size is interpreted as a fraction of frame width; luminance band scales are normalized by 7.5 (default scale sum) for unity default full-band gain; detail scales, ranges (Sharpen Amp -10..10, channel weights -4..4, thresholds/scales clamped) and defaults are clean-room choices where docs give no formula; Scale controls affect luminance bands only while chroma uses Sharpen Chroma and the channel multipliers.
- Not implemented (host/UI-only controls in Sapphire): Load Preset, Save Preset, the Mocha mask/tracking group (Mocha Project, Blur/Opacity/Invert/Resize/Shift/Dilate Mocha, Dilation Quality, Bypass Mocha, Show Mocha Only, Combine Masks) and the Show Small Detail Size widget. Use the host's masking tools or the `matte` input instead.
- Output is RGBA8, same dimensions.

## Presets

| Preset | Description |
| --- | --- |
| `subtle_definition` | Gentle default-style definition: Best, amp 1, edge threshold 0.15, documented band scales, chroma 0.6. |
| `detail_boost` | Stronger detail: amp 1.6, edge threshold 0.45, tiny 4 / small 2 / medium 1.2 / large 1.5, luma 1.2, chroma 0.8. |
| `portrait_soft` | Soft skin-friendly look: amp 0.8, chroma 0.35, tiny 1.5, small_detail_size 0.012, width 0.13. |
| `luma_only` | Luminance-only sharpening (chroma 0), amp 1.3, edge threshold 0.3. |
| `wide_edge` | Broader kernels: small_detail_size 0.02, width 0.25, amp 1.2, edge threshold 0.5. |
| `channel_sculpt` | Per-channel weights red 1.4, green 0.8, blue 1.2, chroma 0.6, amp 1.2. |
| `classic_fast` | Fast quality classic 3x3 cross sharpen, amp 1.2, luma 1, chroma 0.5. |
| `matte_region` | Best sharpening restricted by the matte input (Use Matte on, Luma mask, 5% width blur); pass `--effect-input matte=<path>`. |
| `heavy_crunch` | Aggressive: amp 3, edge threshold 1.0, tiny 4 / small 2.5 / medium 1.5 / large 2.5. |

## Build and test

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_sharpen' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_sharpen' --json
```

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
