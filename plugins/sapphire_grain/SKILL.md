---
name: mainfx-sapphire-grain
description: mainfx-sapphire-grain usage notes for the NinoCut MainFX suite.
---

# Grain

Use `com.themikudev.mainfx.sapphire_grain` (catalog `fx-sapphire-grain`) for coherent colour and/or black-and-white film grain (Sapphire 2027 Grain clean-room remake).

- Defaults: Color Scale [1,1,1], Color Amplitude 0.1, Color Frequency 100, Red/Green/Blue Freq 1, Color Octaves 1, Bw Amplitude 0, Bw Frequency 100, Bw Octaves 1, Seed 0.123, Jitter Frames 1, use_mask off, Mask Use Luma, Blur Mask 0.05, Invert Mask off.
- Colour grain: octave stack of hash value noise per RGB channel; frequency `Color Frequency * RelFreq_c * 2^i`, cell size `max(0.125, min(width,height)/frequency)` px, amplitude `0.5^i` normalised; signed delta `(2n-1) * ColorAmplitude * ColorScale` (Color Scale clamped -4..4). Color Octaves 1..10, clean-room capped at 6 for fuel.
- BW grain: same octave stack as one scalar pattern at `Bw Frequency * 2^j`, delta `(2n-1) * BwAmplitude` added equally to RGB (not multiplied by Color Scale).
- Animation: Seed sets the pattern; Jitter Frames holds it for N frames (0 = frozen, 1 = new every frame, 2 = every other frame).
- Application: added to straight RGB, clamped 0..1, re-premultiplied by source alpha; source alpha preserved.
- Mask: add `--effect-input mask=<png>` with `use_mask: true`; white = grain result, black = source. Luma/Alpha, Gaussian Blur Mask (5-tap separable approximation), Invert Mask.
- Neutral early-out: both amplitudes 0 -> exact identity.
- Presets: `documented_defaults`, `color_bw_mix`, `coarse_16mm`, `fine_mono`, `frozen_35mm`, `heavy_chroma_pulldown`, `masked_color_grain` (needs mask).
- Output: premultiplied RGBA8, same dimensions. Cost: 12 hash2 per colour octave + 4 hash2 per BW octave (worst case 96 hash2/px at the 6-octave cap); 3 matte passes only sample when a mask is active. Not render-verified in the clean-room authoring pass; noise basis, frequency mapping, jitter slicing and 6-octave cap are clean-room approximations.
