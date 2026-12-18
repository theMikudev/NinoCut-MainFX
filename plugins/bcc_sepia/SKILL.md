---
name: mainfx-bcc-sepia
description: mainfx-bcc-sepia usage notes for the NinoCut MainFX suite.
---

# BCC+ Sepia

Use `com.themikudev.mainfx.bcc_sepia` for a clean-room BCC+ Sepia look: warm brown gradient-mapped sepia driven by Rec.709 luminance.

- `--effect-preset classic_sepia` is the default full sepia with white areas preserved; `warm_antique`, `soft_fade` and `deep_brown` vary strength, highlight protection and exposure compensation.
- `amount` (0..100) blends neutral luminance gray toward the sepia gradient; `opacity` (0..100) blends the tinted result over the original; `exposure_compensation` (-2..2 EV) lifts the tinted result.
- `preserve_highlights` (default on) protects luma 0.65..1.0 so whites stay white.
- Grad is off while `grad_size` = 0. Set `grad_size` (1..100), `grad_type`, `angle`, the four corner-pin vectors (`upper_left`, `upper_right`, `lower_right`, `lower_left`) and `nd_brightness` to limit/fade the sepia toward the original image. Presets: `gradient_top`, `gradient_left_nd`, `center_strip`, `corner_pin_grad`, `rotated_grad`.
- `mix_with_original` (0..100, default 0 = full effect) blends back the original; `--effect-preset half_mix` is a 50% blend.
- `view` = Grad (`--effect-preset gradient_view`) displays the raw horizontal sepia gradient ramp as a diagnostic.
- `gpu_rendering` is a parity-only enum with no visual effect. Alpha is preserved and RGB is processed unpremultiplied. Gradients/curves are clean-room approximations, not pixel-identical to Continuum.
