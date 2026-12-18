---
name: mainfx-filmconvert-hazy
description: mainfx-filmconvert-hazy usage notes for the NinoCut MainFX suite.
---

# Hazy

Clean-room FilmConvert Hazy-style mist-filter diffusion for NinoCut (com.themikudev.mainfx.filmconvert_hazy). Use it to bloom highlights, add a soft glow, and gently lower contrast or smooth skin tones.

## Quick use

- Start with a preset: --effect-preset black_mist_1_4 (restrained highlights), mist_1_2 (balanced), white_mist_1_4 (brighter veil), glow_1_2 (tight bloom), dream_4 (wide, soft diffusion).
- Or set params: mist_style (Mist, Black Mist, White Mist, Glow, Dream), strength (0..4, default 1), filter_size (0..100 %, default 40).
- Set input_gamma to match your working space: sRGB (default), Linear, ACEScct, DaVinci WG, PQ HDR. RGB is decoded to linear for diffusion and re-encoded with the same curve.
- Tune response (curve, x = tonal coordinate u_s = (L/(1+L))^style_gamma, y = diffusion weight 0..1) to carve out where diffusion is strongest; highlights-only is the default shape.

## Notes

- strength = 0 returns the source unchanged.
- filter_size drives radius: sigma_wide = (0.01 + 0.0014*filter_size) * min(width,height) * (0.6 + 0.4*strength), sigma_tight = max(0.30*sigma_wide, 0.45).
- Output = base*(1 - scatter*strength) + (glow*strength + lift*strength)*tint in linear, re-encoded; alpha is preserved and transparent pixels emit no glow.
- Animatable: strength, filter_size (and enum params, step interpolation). response is not keyframable.
- No extra inputs required.
