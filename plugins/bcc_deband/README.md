# BCC+ DeBand

NinoCut MainFX effect `com.themikudev.mainfx.bcc_deband` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ DeBand** (catalog `fx-bcc-bcc-image-restoration-bcc-deband`, category BCC Image Restoration), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used.

## Behavior

The documented purpose of BCC+ DeBand is to eliminate banding artifacts by smoothing pixels within banded regions while preserving image detail. The public docs list only **Strength** (amount of debanding) and **GPU Rendering**; no algorithm or numeric ranges/defaults are published.

### Clean-room model

1. **Input**: premultiplied RGBA channels `(r,g,b,a)` are the clamped source pixel. Alpha is preserved from the source pixel. Fully transparent pixels pass through unchanged.
2. **Neutral early-out**: `Strength <= 0` leaves the channels untouched (source passthrough).
3. **Strength** `s = Strength/100`.
4. **Edge-preserving 2-tap vertical filter** (nearest sampling, clamped edges):
   - Center tap (weight 1.0) and one neighbor tap at `(x, y+2)` (2 px below).
   - Range weight: `rw = max(0, 1 - 5.5555556 * (|dR| + |dG| + |dB|))`, i.e. a linear L1 color tolerance of 0.18 across the premultiplied RGB taps. Pixels differing by 1–2 8-bit LSB per channel get weights near 0.9–1.0 and average smoothly; real edges beyond tolerance get weight 0 and are preserved.
   - Filtered RGB: `(center + rw*neighbor) / (1 + rw)` per channel.
5. **Strength blend**: `out = (1 - s)*center + s*filtered` per premultiplied channel.
6. **Dither**: deterministic low-discrepancy dither `fract((x+0.5)*0.7548776662 + (y+0.5)*0.5698402910)`, centered to ±0.5 and scaled by `(1.5/255) * s * alpha` (peak-to-peak 1.5 RGBA8 LSB at Strength 100). It is stable per pixel/frame (no flicker) and breaks residual RGBA8 quantization steps in every gradient orientation.
7. Clamp RGB to RGBA8; `a` stays the source alpha.

`gpu_rendering` is accepted for control parity only; all four options run the same deterministic RGBA8 WASM path. Mocha masks, Pixel Chooser, Compare Mode and Beat Reactor are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| strength | float | 50 | 0..100 (percent) | Amount of debanding; blends smoothed RGB and scales dither (peak-to-peak 1.5 RGBA8 LSB at 100). 0 = neutral early-out. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented BCC rendering preference; no output difference in NinoCut WASM. |

## Presets

| Preset | Description | Strength |
| --- | --- | --- |
| subtle_cleanup | Light debanding for mildly banded 8-bit footage. | 20 |
| standard_deband | Balanced default debanding strength. | 50 |
| strong_smooth | Aggressive smoothing and dither for heavy banding. | 80 |
| maximum_smooth | Maximum smoothing and dither for 8-bit gradients. | 100 |
| broadcast_sky | Moderate deband tuned for blue-sky gradients. | 65 |
| dark_gradient | Gentle deband for shadow gradients. | 35 |

## Fuel budget and verified limits

The SDK 1.8.0 per-call fuel budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`; at 1080×1080 that is about 1195 fuel per pixel. Verified probes at 1080p showed that bilinear input sampling is far more expensive than nearest sampling and that even a single-tap bilinear RGBA kernel exhausted the budget. The final kernel (3 nearest RGB samples, L1 range weights, low-discrepancy fract dither) was tuned to fit:

- **Verified passing:** 64×64 CLI workflow (default + all six presets), and square perf renders `maximum_smooth` at 512×512, 720×720 and 1080×1080 with the 1.8.0 CLI.
- **Verified failing during development (not shipped):** 13-tap/9-tap bilinear bilateral kernels and a 5-tap nearest kernel exhausted fuel at 512×512; a 3-tap nearest vertical+two-neighbor variant with full math passed 720×720 but exhausted fuel at 1080×1080.

Consequences of the compact kernel: only the downward vertical neighbor is used, so smoothing has a slight downward bias at Strength 100 and does not directly average horizontal neighbors; dither handles steps in all orientations and is the primary anti-banding mechanism at low Strength. The algorithm, constant tolerance 0.18, fixed 2 px tap, and low-discrepancy dither are clean-room choices because the docs publish no internals. There is no temporal state, extra input or pass.
