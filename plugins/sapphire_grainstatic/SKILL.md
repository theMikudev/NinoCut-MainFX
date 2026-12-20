---
name: mainfx-sapphire-grainstatic
description: mainfx-sapphire-grainstatic usage notes for the NinoCut MainFX suite.
---

# GrainStatic

Use `com.themikudev.mainfx.sapphire_grainstatic` (catalog `fx-sapphire-grainstatic`) for incoherent per-pixel white static (Sapphire 2027 GrainStatic clean-room remake).

- Defaults: Color Scale [1,1,1], Color Amplitude 0.1, Bw Amplitude 0, use_mask off, Mask Use Luma, Blur Mask 0.05, Invert Mask off.
- Colour static: per channel `(hash3(...)*2-1) * ColorAmplitude * ColorScale` (scale clamped -4..4). BW static: one signed scalar `* BwAmplitude` added equally to RGB (not tinted by Color Scale). No pixel-to-pixel coherence.
- Animation: static is re-randomised every frame (key includes `(floor(frame)+1)*17.31`); GrainStatic documents no Seed/Jitter controls.
- Application: added to straight RGB, clamped 0..1, re-premultiplied by source alpha; source alpha preserved.
- Mask: add `--effect-input mask=<png>` with `use_mask: true`; white = grain result, black = source. Luma/Alpha, Gaussian Blur Mask (fixed 5-tap separable approximation), Invert Mask.
- Neutral early-out: both amplitudes 0 -> exact identity.
- Presets: `documented_defaults`, `mono_static`, `heavy_color_static`, `analog_snow`, `masked_static` (needs mask), `inverted_matte_static` (needs mask).
- Output: premultiplied RGBA8, same dimensions. Cost: 4 hash3 per pixel, no loops; 3 matte passes only sample when a mask is active. Not render-verified in the clean-room authoring pass; hash basis and per-frame animation are clean-room approximations.
