---
name: mainfx-bcc-grade
description: mainfx-bcc-grade usage notes for the NinoCut MainFX suite.
---

# BCC+ Grade

Effect id `com.themikudev.mainfx.bcc_grade`. Use for full color grading with a Master group plus independent Shadows, Midtones and Highlights ranges.

- `view`: Output, Shadows, Midtones, Highlights (grayscale tonal masks; static enum) - inspect masks while tuning Position/Range.
- Master group (`master_*`): Hue (-180..180 deg), Saturation/Brightness/Contrast/Gamma/Temperature/Cyan-Magenta/Red/Green/Blue (-100..100%), plus Flash Amount (0..100%) and Flash Color.
- Each tonal group (`shadows_*`, `midtones_*`, `highlights_*`) has Position (default 25/50/75%), Range (default 50%) and the same 10 color/tone adjustments. Weights come from source Rec.709 luma; Shadows/Highlights fade over Range beyond Position, Midtones is a symmetric window with Range as half-width.
- Temperature: positive = cooler/bluer, negative = warmer/redder. Gamma: positive lightens, negative darkens. Contrast pivots around 0.5.
- `mix_with_original` 0..100% (0 = graded, 100 = original). Optional `matte` input + `use_matte` (white = grade, black = original; Output view only).
- `gpu_rendering` is a compatibility enum with no effect on f32 output.
- Presets: `neutral`, `teal_orange`, `warm_film`, `cool_cinema`, `bleach_highlights`, `flash_fade`, `blue_shadows`, `warm_skin`, `shadows_mask_view`, `midtones_mask_view`, `highlights_mask_view`.
- Single pass, no texture taps/loops. Master and tonal blocks early-out when neutral; tonal candidate math runs only where the weight is non-zero. Formulas and clean-room approximations are documented in README.md.
