---
name: mainfx-filmconvert-halation
description: mainfx-filmconvert-halation usage notes for the NinoCut MainFX suite.
---

# Halation

Use `com.themikudev.mainfx.filmconvert_halation` to add a red-orange halation glow around highlights for a celluloid film finish.

- `input_gamma`: sRGB (default), Linear, Rec.709, ACEScg (linear) or DCI-P3 (2.6) to match the plate's working space; the output is re-encoded with the same curve.
- `amount` (0..4), `radius` (0..200 px), `threshold` (0..1) and `threshold_softness` shape glow strength, spread and which highlights emit.
- `halo_color` defaults to red-dominant #ff3b1f; `highlights_only` false lets the whole image glow; `composite` is Add or Screen.
- Presets: `subtle_35mm`, `classic_35mm`, `strong_red`, `wide_diffusion`, `linear_hdr`.
- No extra inputs; alpha is preserved unchanged and the glow is premultiplied/clamped to source alpha.
