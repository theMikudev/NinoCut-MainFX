---
name: mainfx-bcc-deblock
description: mainfx-bcc-deblock usage notes for the NinoCut MainFX suite.
---

# BCC+ DeBlock

Use `com.themikudev.mainfx.bcc_deblock` to reduce blocking artifacts from high-compression footage. The official page documents only GPU Rendering, so all tuning parameters are clean-room additions. Boundary-adjacent pixels are smoothed with a [1,3,3,1]/8 4-tap stencil across each block boundary only when the luma step across that boundary is at most Edge Threshold; alpha is preserved.

## Key parameters
- `strength` 0..100% (default 60): blend amount at gated boundaries. 0 = neutral early-out.
- `edge_threshold` 0..0.5 normalized luma (default 0.06): maximum cross-boundary luma step treated as a blocking artifact; larger real edges are preserved. Lower = safer for detail, higher = stronger smoothing.
- `block_size` int 4..16 px (default 8): block grid size (8 for common 8x8 DCT codecs, 4 fine transforms, 16 macroblocks).
- `mix_with_original` 0..100% (default 0): 0 = full deblocking, 100 = original source (early-out).
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`light_8x8`, `standard_8x8`, `strong_8x8`, `fine_4x4`, `macroblock_16x16`, `detail_safe`, `broadcast_heavy`, `half_mix`.

## Notes
- Single pass, max 4 taps (center + 3 nearest neighbours) per active non-edge boundary pixel; only boundary-adjacent pixels sample, so interior pixels do zero sampling. No loops, passes, buffers or extra inputs.
- Horizontal boundaries win at block corners (vertical skipped there) to keep every pixel within 4 taps. Not a DCT-domain or iterative deblocker; only boundary-adjacent pixels are filtered.
- Clean-room approximation: Rec.709 luma gate, normalized luma threshold, 4-tap boundary low-pass. Output is source-sized RGBA8, alpha preserved.
