---
name: mainfx-bcc-reflector
description: BCC+ Reflector (bcc_reflector) usage notes for the NinoCut MainFX suite.
---

# BCC+ Reflector

Use `com.themikudev.mainfx.bcc_reflector` — Lifts shadow regions with additive reflector light. A luminance window (Position = shadow center, Range = window width) selects shadow pixels; Brightness and Color add colored fill light there, with optional matte input limiting the effect and a Matte view showing the shadow selection.

## Quick use

- Presets: `silver_fill`, `gold_fill`, `deep_shadows_only`, `broad_soft_bounce`, `strong_sunset_gold`, `matte_preview`.
- Params: `view`, `brightness`, `color`, `position`, `range`, `gpu_rendering`.
- Extra input: `matte` (matte, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; source alpha is preserved.

## Notes

- `view` = Output (final image) or Matte (grayscale shadow-window diagnostic, premultiplied by source alpha).
- Shadow window: `position` (0..100 %, default 25) is the window center luminance; `range` (0..100 %, default 50) is the window width (`pos ± range/2`, one-sided `1 - smoothstep` falloff).
- `brightness` (0..4, default 1) is the additive reflector intensity; `color` tints the lift (default warm gold `#ffd27a`, use `#ffffff` for silver). `brightness` = 0 is a pass-through.
- Optional `matte` input (--effect-input matte=<image>) limits reflection to bright matte areas.
- Clean-room approximation: luminance-windowed additive lift, not the vendor algorithm; `gpu_rendering` is compatibility-only. Zero source taps, at most one matte tap per pixel.
