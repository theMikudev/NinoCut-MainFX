---
name: mainfx-bcc-cross-processing
description: mainfx-bcc-cross-processing usage notes for the NinoCut MainFX suite.
---

# BCC+ Cross Processing

Use `com.themikudev.mainfx.bcc_cross_processing` for chemical cross-processed film looks: skewed color, strong contrast and boosted saturation in one per-pixel pass.

## Key parameters
- `amount` 0..100% (default 100; 0 = neutral early-out): blend from source to processed look.
- `process` enum: `Slide in Print (E6 to C41)` (yellow-green highs, cyan-blue lifted shadows) or `Print in Slide (C41 to E6)` (magenta-pink highs, violet shadows).
- `curve_graph` 0..100% (default 55): strength of the built-in channel S-curves approximating the FX Editor Curve Graph.
- `rgb` master and `red` / `green` / `blue` trims, -100..100% (default 0): exposure-style channel gains.
- `mix_with_original` 0..100% (default 0; 100 = source): blend back to the untouched source.
- `gpu_rendering` is a parity-only no-op (same deterministic RGBA8 result for all options).

## Presets
`e6_in_c41_classic`, `print_in_slide`, `cyan_shadows`, `sunkissed`, `faded_editorial`, `punchy_fashion`.

## Notes
- Single pass, no extra inputs, source-sized RGBA8, premultiplied alpha preserved.
- Colors are intentionally non-neutral at Amount 100; use Amount or Mix with Original for subtle grades.
- Clean-room formulas and approximations are documented in README.md.
