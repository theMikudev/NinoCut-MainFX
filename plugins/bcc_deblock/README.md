# BCC+ DeBlock

NinoCut MainFX effect `com.themikudev.mainfx.bcc_deblock` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ DeBlock** (catalog `fx-bcc-bcc-image-restoration-bcc-deblock`, category BCC Image Restoration), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC+ DeBlock is to automatically help remove blocking artifacts caused by high compression factors. The public docs list only **GPU Rendering** (Default, 16 Bit Float, 32 Bit Float, Disabled) and give no algorithm, tuning controls, defaults or ranges.

### Clean-room model

Because no tuning controls are documented, this plugin adds clearly labeled clean-room controls: **Strength**, **Edge Threshold**, **Block Size** and **Mix with Original**. GPU Rendering is parity-only.

1. **Input / alpha**: RGBA8 premultiplied source pixel. Block detection uses luma `Y = 0.2126 R + 0.7152 G + 0.0722 B`. Alpha is preserved.
2. **Neutral early-outs** leave the initialized source channels untouched: Strength 0, Mix with Original 100, or fully transparent pixels.
3. **Block boundaries**: `B = round(Block Size)` clamped to 4..16 px. Vertical boundaries lie between pixel columns `k*B - 1` and `k*B`; horizontal boundaries likewise between rows. A pixel is boundary-adjacent horizontally when `x mod B == 0` (first column, boundary on its left, unless x=0) or `x mod B == B-1` (last column, boundary on its right, unless x=width-1); vertically analogously.
4. **Adaptive gate**: the immediate neighbour across the boundary is sampled nearest with clamped edges. The smoothing is applied only if the absolute luma step `|Y_center - Y_neighbour| <= Edge Threshold`. Larger steps are treated as real image edges and preserved.
5. **4-tap cross-boundary stencil**: weights `[1,3,3,1]/8` over the four pixels straddling the boundary. For a pixel on the left side the taps are `x-1, x, x+1, x+2`; for a pixel on the right side they are `x-2, x-1, x, x+1`. The same stencil value is produced for both sides of a boundary, reducing the block step. When gated in, two outer taps are sampled per channel plus the immediate neighbour and center: **center + 3 neighbours = 4 taps per pixel** (9 scalar RGB fetches). When gated out only the immediate neighbour (3 scalar fetches) is read.
6. **Orientation priority**: horizontal boundaries are processed first. Pixels on both a horizontal and vertical boundary (block corners) use only the horizontal stencil, so the kernel never exceeds 4 taps. Pixels with no active boundary do zero sampling.
7. **Strength / Mix**: `amt = (Strength/100) * (1 - Mix/100)`; output `mix(center, stencil, amt)` per premultiplied RGB channel, clamped to RGBA8.

`gpu_rendering` is accepted for control parity only; all options run the same deterministic RGBA8 WASM path. Mocha/PixelChooser masks, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Clean-room approximations and limits

- The official docs do not document any deblocking controls beyond GPU Rendering. Strength, Edge Threshold, Block Size and Mix with Original are clean-room tuning parameters, not claimed to match hidden BCC controls.
- The filter is a single-pass boundary low-pass with an edge gate, not an iterative DCT-domain deblocker or a full H.264 in-loop filter. It smooths pixels adjacent to boundaries only; pixels deeper inside blocks are untouched.
- At corners the vertical stencil is skipped to respect the 4-tap kernel cap, so corner artifacts are only horizontally smoothed.
- Luma uses Rec.709 coefficients; Edge Threshold is a normalized 0..0.5 luma step. Block Size is an integer 4..16 px; no chroma subsampling or 4:2:0 alignment is modelled.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| strength | float | 60 | 0..100 % | Smoothing amount at gated boundary pixels; 0 = identity early-out. |
| edge_threshold | float | 0.06 | 0..0.5 normalized luma | Maximum cross-boundary luma step that is smoothed; larger steps are preserved as edges. |
| block_size | int | 8 | 4..16 px | Size of the block grid (8 = common 8x8 DCT blocks). |
| mix_with_original | float | 0 | 0..100 % | 0 = full deblocking, 100 = original source (identity early-out). |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Strength / Edge Threshold / Block Size / Mix |
| --- | --- | --- |
| light_8x8 | Gentle 8x8 cleanup. | 35 / 0.04 / 8 / 0 |
| standard_8x8 | Balanced default 8x8 deblocking. | 65 / 0.06 / 8 / 0 |
| strong_8x8 | Strong smoothing for heavy compression. | 95 / 0.12 / 8 / 0 |
| fine_4x4 | Fine 4x4 transform grid. | 55 / 0.05 / 4 / 0 |
| macroblock_16x16 | Coarse 16x16 macroblock grid. | 55 / 0.05 / 16 / 0 |
| detail_safe | Low threshold preserving fine edges. | 50 / 0.02 / 8 / 0 |
| broadcast_heavy | Maximum smoothing, wide gate. | 100 / 0.20 / 8 / 0 |
| half_mix | Strong deblocking mixed 50/50. | 80 / 0.08 / 8 / 50 |

## Fuel and performance

SDK 1.8.0 budget per image call is `min(2,000,000,000, 200,000,000 + width*height*1024)` (about 1195 fuel/pixel at 1080x1080). Only boundary-adjacent pixels sample: at Block Size 8 roughly 44% of pixels lie next to a horizontal or vertical boundary (about 23% at 16 px), and each active non-edge pixel reads 9 scalar RGB values (center + 3 nearest neighbours). Real edges gated out by Edge Threshold read only 3 scalar values; non-boundary pixels, Strength 0, Mix 100 and transparent pixels read none. Single pass, no loops, passes, buffers or extra inputs. Build validation uses SDK 1.8.0 `Build.exe --check` / build; large HD frames with low thresholds and 4 px blocks are the heaviest case.

## Files

`marketplace.json`, `effect.ncut`, `README.md`, `SKILL.md`.
