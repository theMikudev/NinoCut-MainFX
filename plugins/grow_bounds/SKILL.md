---
name: mainfx-grow-bounds
description: mainfx-grow-bounds usage notes for the NinoCut MainFX suite (custom-sized output).
---

Use `com.themikudev.mainfx.grow_bounds` ("Grow Bounds (native After Effects effect)", catalog `fx-native-grow-bounds`) to enlarge the rendered frame by padding pixels around the source. It is a custom-sized RGBA8 output plugin: output size is `(source width + 2*pixels) x (source height + 2*pixels)`, and bounds origin is reported as `(offset_x, offset_y)`.

## Parameters

- `pixels` (int, default 20, 0..4096, animatable): pixels added to each side. Keep static in multi-frame renders because changing frame dimensions fails with `invalid_state`.
- `anchor` (enum, Center | Top Left | Top Right | Bottom Left | Bottom Right; default Center): border distribution. Center uses offset (pixels, pixels); Top Left (0,0); Top Right (2*pixels, 0); Bottom Left (0, 2*pixels); Bottom Right (2*pixels, 2*pixels).
- `edge_mode` (enum, Transparent | Clamp | Mirror | Repeat; default Transparent): Transparent leaves added pixels (0,0,0,0); Clamp replicates edge pixels; Mirror reflects without duplicating the edge pixel; Repeat tiles with floor modulo.

## Presets

`subtle_20` (20 px, Center, Transparent), `medium_100` (100 px), `large_300` (300 px), `no_grow` (0 px, no-op), `clamp_edges` (48 px Clamp), `mirror_edges` (48 px, Bottom Right, Mirror), `repeat_edges` (32 px, Top Left, Repeat), `bottom_left_anchor` (32 px, Bottom Left, Transparent).

## Examples

- Grow a 64x64 frame with a transparent 20 px border: `--effect-plugin com.themikudev.mainfx.grow_bounds` -> 104x104, bounds (20,20).
- Extend edges for a later blur or shadow: `--effect-preset clamp_edges` -> 160x160 with replicated borders.
- Only grow right and bottom: `--effect-preset repeat_edges` or anchor Top Left.

## Limits

4 nearest samples/px, no passes/state/inputs, 200M image fuel per frame, host limits max dimension 16384 and 256 MiB output. Not usable as a node plugin effect (custom-sized output changes region dimensions). PNG/JPEG/WebP output files contain the full grown frame; bounds origin is exposed as `EffectOutput.bounds` only.
