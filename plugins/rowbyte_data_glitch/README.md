# Rowbyte Data Glitch

NinoCut MainFX effect `com.themikudev.mainfx.rowbyte_data_glitch`. Clean-room remake of the documented **Rowbyte Data Glitch** (TV Distortion Bundle) controls from `research/parts/vendor_rowbyte_b.md`; no vendor source or binaries were used. Official defaults, ranges and internal formulas are unpublished, so every value, generator model and formula below is an explicit clean-room definition.

## Function

Simulates modern digital glitches (compression artifacts on satellite/cable transmissions, damaged disks, data corruption). Four generators — **Scan**, **Block**, **Offset** and **Rect** — each have Amount, Amplitude, channel targeting and per-channel seed options, combined with Glitch Count, Image/Strip scanning, RGB/YUV color space, Compression Quality (with optional Quality Image Map), Block Image Map and Alpha Mode.

## Global model

- **Time/seed:** `tick = floor(time * Animation Rate + 0.0001) + Seed * 13`; base hash seed `base = tick*13.31 + stripIndex*47.17 + Seed*0.731`. Animation Rate 0 freezes the pattern. All pattern draws are deterministic hashes of base seed + generator offset + optional channel offset `c*31.7` when Per Channel Seed is on (c = 0,1,2).
- **Scan Type:** Image = one region (strip height = frame height, strip index 0); Strip = regions of `clamp(Strip Size, 4, 1024)` px rows, each with strip index `floor(y/Strip Size)` and local row `ly = y - stripIndex*Strip Size`. Scan, Block and Rect patterns stay inside the current strip; Trigger/row logic uses local `ly`.
- **Generator channel targeting:** Apply ... To enum indices 0..3 = All, Red/Y, Green/U, Blue/V. A generator affects channel c when All or when `abs(selector - 1 - c) < 0.25`. RGB channels are c=0,1,2; YUV channels are c=0 (Y), c=1 (U), c=2 (V).
- **Glitch Count:** `gc = clamp(Glitch Count, 1, 32)` multiplies trigger probabilities, band counts, block density and rect grid subdivision.

## Generators (per channel c, applied in this order)

1. **Scan Glitch:** probability `p = clamp(0.14 * Amount * gc, 0, 0.85)`. Two candidate trigger lines per image/strip: row `ty = floor(hash * stripHeight)`, triggered when a second hash < p (second trigger uses 0.6p and weight 0.6; first weight 1.0). A pixel on local row `ly >= ty` is affected by all triggered lines above it: strength `sl = sl0 + sl1` (0..1.6). Following lines get horizontal shift `(hash-0.5)*2 * sl * Amplitude * 0.9 px` and channel addition `sl * Amplitude * 0.55` (higher amplitude brightens; chroma U/V additions are scaled 0.6 in YUV).
2. **Offset Glitch:** band count `gc * Amount * 2` (min 1), band height `stripHeight / max(1, bands)`; band index `floor(ly / bandHeight)`. Band offset triggers when hash < clamp(0.6 * Amount, 0, 0.9): horizontal shift `(hash-0.5)*2 * Amplitude * width * 0.45 px`, vertical shift `(hash-0.5)*2 * Amplitude * 12 px`. Offsets wrap by repeat sampling.
3. **Rect Glitch:** grid `rn = max(1, round(sqrt(gc * Amount * 1.5)))` cells across the region; each cell is a rectangle trigger when hash < clamp(0.75 * Amount, 0, 0.9). Active rectangles inset 0..35% per side via hashes. Interior local UV is optionally mirrored in U/V, optionally transposed (swapped), zoomed by `1/(1 + 0.8*Amplitude)` around the rect center and panned by up to ±0.35*Amplitude of the rect, clamped to the rect. The pixel samples the rect-mapped coordinate and receives channel addition `(hash-0.5)*2 * Amplitude * 0.55`.
4. **Block Glitch (last, overrides rect):** block size `clamp(8 + 10*(1 - Amplitude), 4, 24) px`; block coordinates `floor(x/bs), floor(ly/bs)`. Density `clamp(0.11 * Amount * gc * blockMapLuma, 0, 0.9)`; active blocks (hash < density) relocate the sample to a hashed position anywhere in the current strip/image and add channel corruption `(hash-0.5)*2 * Amplitude * 0.9`. If Block Map is missing, blockMapLuma = 1; dark map pixels suppress blocks.

## Sampling, color space, compression and alpha

- **Sampling:** all generator shifts/relocations are combined into one coordinate `(x+dx, y+dy)` per channel and sampled with nearest filter and repeat wrap (each channel is sampled independently so per-channel seeds/targets separate channels). RGB selects the matching R/G/B component; YUV converts the sampled RGB to BT.601 full-range YUV (Y = 0.299R + 0.587G + 0.114B; U = -0.168736R - 0.331264G + 0.5B + 0.5; V = 0.5R - 0.418688G - 0.081312B + 0.5), applies glitches per Y/U/V channel, then decodes back to RGB (R = Y + 1.402(V-0.5); G = Y - 0.344136(U-0.5) - 0.714136(V-0.5); B = Y + 1.772(U-0.5)), clamped 0..1.
- **Compression Quality:** effective quality `q = clamp(Compression Quality/100, 0, 1) * qualityMapLuma`, where optional Quality Image Map gives normalized luma 0..1 (black = zero quality, white = full; absent = 1). If `q < 0.9995`, each RGB channel is step-quantized: `step = 1/255 + (1-q)^2 * 0.42`, `out = round(clamp(out,0,1)/step)*step`. At q=1 only 8-bit rounding remains; lower quality gives coarser posterized/blocky channel banding.
- **Optional inputs:** Quality Map and Block Map are image inputs sampled nearest at normalized frame coordinates, so any map resolution aligns to the frame. RGB is taken as premultiplied luma.
- **Alpha Mode (clean-room interpretation):** **Normal** samples premultiplied source colors, output alpha = source alpha at the current pixel, RGB clamped to alpha. **Opaque** discards alpha before the effect by unpremultiplying each source tap against its tap alpha (full colors glitched even on soft edges), output alpha forced to 1. **Force** keeps premultiplied taps like Normal and forces output alpha to 1 (opaque transition-friendly output). Opaque and Force both output opaque frames; Opaque recovers straight tap colors, Force retains premultiplied edge shading.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `glitch_count` | int | 4 | 1..32 | Global | Multiplies all generator amounts. |
| `animation_rate` | float | 12 steps/s | 0..60 | Global | Pattern evolution speed; 0 = frozen. |
| `scan_type` | enum | Image | Image, Strip | Global | Whole image vs independently seeded strips. |
| `strip_size` | float | 64 px | 4..1024 | Global | Strip height in Strip mode. |
| `seed` | int | 1 | 0..9999 | Global | Random seed. |
| `color_space` | enum | RGB | RGB, YUV | Global | Glitch color space. |
| `compression_quality` | float | 75 % | 0..100 | Compression | Lower = coarser quantization/glitchier. |
| `scan_glitch_amount` | float | 25 % | 0..100 | Scan Glitch | Trigger probability. |
| `scan_glitch_amplitude` | float | 25 % | 0..100 | Scan Glitch | Following-line shift/brightening amplitude. |
| `scan_apply_to` | enum | All | All, Red / Y, Green / U, Blue / V | Scan Glitch | Channel targeting. |
| `scan_per_channel_seed` | bool | false | — | Scan Glitch | Independent seed per channel. |
| `block_glitch_amount` | float | 15 % | 0..100 | Block Glitch | Block density. |
| `block_glitch_amplitude` | float | 40 % | 0..100 | Block Glitch | Scramble strength and block size. |
| `block_apply_to` | enum | All | All, Red / Y, Green / U, Blue / V | Block Glitch | Channel targeting. |
| `block_per_channel_seed` | bool | false | — | Block Glitch | Independent seed per channel. |
| `offset_glitch_amount` | float | 20 % | 0..100 | Offset Glitch | Band offset probability/count. |
| `offset_glitch_amplitude` | float | 25 % | 0..100 | Offset Glitch | Band shift amplitude. |
| `offset_apply_to` | enum | All | All, Red / Y, Green / U, Blue / V | Offset Glitch | Channel targeting. |
| `offset_per_channel_seed` | bool | false | — | Offset Glitch | Independent seed per channel. |
| `rect_glitch_amount` | float | 15 % | 0..100 | Rect Glitch | Rect density. |
| `rect_glitch_amplitude` | float | 35 % | 0..100 | Rect Glitch | Remap/zoom and tint strength. |
| `rect_apply_to` | enum | All | All, Red / Y, Green / U, Blue / V | Rect Glitch | Channel targeting. |
| `rect_per_channel_seed` | bool | false | — | Rect Glitch | Independent seed per channel. |
| `alpha_mode` | enum | Normal | Normal, Opaque, Force | Alpha | Alpha/opaque handling (see above). |

**Inputs:** `quality_map` (optional, role map) and `block_map` (optional, role map), passed with `--effect-input quality_map=<png>` / `--effect-input block_map=<png>`. **Output:** RGBA8, dimensions same as source, bounds 0,0.

## Presets

| Preset | Description |
| --- | --- |
| `satellite_transmission` | Balanced Image-mode broadcast corruption with moderate compression. |
| `block_storm` | Dense scrambled block noise with light scans/offsets in RGB. |
| `scan_cascade` | Heavy cascading scan-line glitches in Strip mode with independent strips. |
| `rgb_data_mosh` | Per-channel seeded offsets, rects and blocks separating color tearing in RGB. |
| `yuv_chroma_corruption` | YUV glitches targeting U/V chroma with offset bands and coarse compression. |
| `frozen_artifact` | Static frozen dense block/rect pattern (Animation Rate 0). |
| `graphics_strip_glitch` | Strip-mode Force-alpha glitch tuned for type and logos. |
| `clean_feed` | All glitch amounts 0, quality 100, Normal alpha (pass-through baseline). |

## Clean-room definition, limits and approximations

- **Defaults/ranges:** chosen here (not vendor-published): Glitch Count 4, Animation Rate 12 steps/s (clean-room addition for temporal evolution), Image mode, Strip Size 64 px, Seed 1, RGB, Compression Quality 75%, Scan 25%/25% All, Block 15%/40% All, Offset 20%/25% All, Rect 15%/35% All, all per-channel seeds off, Alpha Mode Normal. Amplitude is expressed as 0..100% in all generators; vendor amplitude units are undocumented (Scan "brighter", Block/Offset/Rect "scrambled").
- **Approximations:** compression is per-channel step quantization rather than real DCT/entropy coding; Scan triggers use two analytic candidate trigger rows per region (equivalent to a dense cascade of following-line effects, computed without scanning prior rows); scan/block/offset/rect effects are compact hashed analytic fields; each channel independently samples its regenerated position with nearest repeat taps. Opaque/Force alpha semantics are an explicit clean-room interpretation of the short public descriptions. Maps are normalized-sampled nearest; quality map luma uses premultiplied RGB.
- **Not implemented:** actual codec/encoding pipeline, per-pixel scanline history buffers, vendor watermark/registration, AE/Premiere host specifics, undocumented factory presets. **Fidelity:** clean-room approximation, not pixel-identical to Rowbyte.
- **Performance / fuel:** single shader, no passes. 3-channel loop: each channel uses 3 nearest RGB taps plus 1 alpha tap when Alpha Mode is Opaque (9-12 source taps per pixel); base alpha 1 tap; optional maps add 3 taps each only if supplied. Early-outs: each active generator is skipped when its amount (or block map luma) is 0; single-tap channel selection keeps worst case compact (up to 19 nearest taps with both maps and Opaque). Budget: `min(2,000,000,000, 200,000,000 + width*height*1024)`; no CLI renders were run in this wave.
- **Determinism:** stateless and deterministic pure function of pixel, time, parameters, seeds and optional maps. Output RGBA8 at source dimensions, 32-bit float math.
