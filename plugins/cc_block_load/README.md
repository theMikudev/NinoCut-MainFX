# CC Block Load

NinoCut MainFX effect `com.themikudev.mainfx.cc_block_load` (After Effects 27.0.1 Stylize, Cycore CC Block Load, catalog `fx-native-cc-block-load`).

CC Block Load simulates the progressive loading of the source layer: **Completion** advances a blocky, scan-ordered reveal and **Scans** sets how many resolution refinement stages the layer goes through before it is fully loaded. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Formula (explicit NinoCut definition)

Let `W, H` be the frame size, `D = max(W, H)`, `N = max(1, round(Scans))`, `c = clamp(Completion, 0, 100) / 100`.

1. Stage position:
   - Start Cleared **on**: `u = c * N`
   - Start Cleared **off**: `u = 1 + c * (N - 1)` (the first scan is pre-completed at Completion 0)
   - `k = floor(u)`, `p = u - floor(u)`; if `k > N - 1` then `k = N - 1`, `p = 1`.
2. Block size of refinement stage `k` (geometric from `D` down to 1 px):
   - `bs(k) = max(1, floor(D / D^(k / (N - 1)) + 0.5))` for `N > 1`; `bs = 1` for `N = 1`.
   - Examples for `D = 64, N = 8`: block sizes 64, 35, 19, 10, 5, 3, 1, 1 px.
3. Grid cell of pixel `(x, y)`: `gx = floor(x / bs)`, `gy = floor(y / bs)`, `cols = ceil(W / bs)`, `rows = ceil(H / bs)`.
   - Cell threshold (vertical column-major scan, top to bottom then left to right): `th = (gx + (gy + 0.5) / rows) / cols` in `[0, 1)`.
   - Cell sample point: center of the cell, `cx = gx*bs + (min(bs, W - gx*bs) - 1) / 2` (same for `cy`); for 1 px cells this is exactly `(x, y)`.
4. Per pixel:
   - If `th < p`: sample the source at the stage-`k` cell center.
   - Else if `k > 0`: sample the source at the stage-`(k - 1)` cell center (the previous coarser scan stays visible).
   - Else: output premultiplied RGBA `(0, 0, 0, 0)` (not yet loaded).
5. Sampling filter: **Bilinear on** uses filter 1 (bilinear), **off** uses filter 0 (nearest), clamped to the layer edges. At Completion 100 the stage block size is 1 px, so the result is the exact source.

## Defaults and NinoCut choices

Adobe does not document numeric defaults for Completion, Scans, Start Cleared or Bilinear. NinoCut defaults: **Completion 0%**, **Scans 8**, **Start Cleared off**, **Bilinear off**. Ranges: Completion 0..100%, Scans 1..32. With Start Cleared off, Completion 0 shows the single coarsest scan block completed (as documented: "starts with the first scan completed"); with Start Cleared on, Completion 0 outputs a fully transparent frame.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Completion percentage of the transition; 0 = not loaded (or first scan only), 100 = fully loaded at 1 px. Keyframe to animate the progressive load. |
| scans | int | 8 | 1..32 | Number of resolution refinement scans performed over the transition. 1 = no refinement (blocks stay 1 px); higher values add coarser block stages before full resolution. |
| start_cleared | bool | false | bool | When true the layer starts invisible at Completion 0; when false it starts with the first (coarsest) scan already completed. |
| bilinear | bool | false | bool | Bilinear filtering during pixel scans, giving a softer, less blocky transition. Off = nearest filtering. |

## Inputs

None (uses `source` only).

## Presets

- **start_cleared**: Completion 0 with Start Cleared on: layer starts invisible.
- **first_scan**: Completion 0 with Start Cleared off: only the first (coarsest) scan is visible.
- **quarter**: 25% loaded after one refinement stage.
- **half**: 50% loaded, block reveal from the top-left.
- **three_quarter_bilinear**: 70% loaded with bilinear filtering for softer blocks.
- **loaded**: Completion 100: full-resolution source.
- **single_scan**: Scans 1: a single 1-pixel column-major wipe with no block refinement.
- **fine_scans**: 16 refinement scans with bilinear filtering, 60% loaded.

## Limits and edge cases

- The documented AE scan pattern and block geometry are not published; the geometric block-size ladder and column-major threshold order are NinoCut's closed-form reconstruction, not a bit-exact Cycore match.
- Output stays the same frame; unloaded pixels are transparent (premultiplied zero), so the layer behind shows through when composited.
- Cost is at most one nearest/bilinear source lookup per pixel; the previous-stage fallback is a second evaluation of the same closed-form expression, not an extra pass.
- Completion and Scans are animatable; keyframe Completion 0..100 for the loading wipe.
