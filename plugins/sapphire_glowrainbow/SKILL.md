---
name: mainfx-sapphire-glowrainbow
description: mainfx-sapphire-glowrainbow usage notes for the NinoCut MainFX suite.
---

# GlowRainbow

Use `com.themikudev.mainfx.sapphire_glowrainbow` (catalog `fx-sapphire-glowrainbow`) for a clean-room Sapphire 2027 GlowRainbow (S_GlowRainbow) effect.

- Defaults: Brightness 0.8, Color #ffffff, Glow Saturation 1, Threshold 0.5, Threshold Add Color #000000, Glow Width 0.42, Frequency 12, Frequency Red 1, Frequency Green 0.9, Frequency Blue 0.8, Phase 0, Phase Speed 1, Phase Red/Green/Blue 0, Show Result, Combine Screen, Affect Alpha 1, Glow From Alpha 0, Glow Under Source 0, Light Background 0, Source Opacity 1, Bg Brightness 1, Invert Matte off, Opacity Normal, Show Glow Width on (inert UI toggle).
- Emission (gr_prep): weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1), te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)); emission = mix(sourceRGB * matte * e_rgb, matteLuma * e_alpha, Glow From Alpha); pass alpha = e.
- Spread (gr_h, gr_v): RGBA 5-tap Gaussian, tap spacing = 0.25 * Glow Width * max(w,h) px -> blurred emission RGB and blurred weight M. Spacing < 0.01 px copies centre.
- Spectrum: d = clamp(1 - 2 * clamp(M, 0, 1), 0, 1) (0 at threshold edge, 1 far into darker side); phase_c = Phase + Phase Speed*time + Phase_c + Frequency * Frequency_c * d; rainbow_c = 0.5 + 0.5*cos(2*pi*phase_c); Glow Saturation scales chroma around Rec.709 luma (0 = monochrome, negative inverts).
- Shader: glow = blurredEmission * (1 - 0.75 * localWeight) * Brightness * Color * saturation(rainbow); composite identical to the shared house composite (Combine, Light Background, Glow Under Source, Affect Alpha, Source Opacity, Bg Brightness, Opacity). Rainbow mean is 0.5, so raise Brightness to 1.6+ for strong color; high Frequency can alias on the 5-tap falloff.
- Optional inputs: background / matte via --effect-input background=<png> / matte=<png>. Show Threshold outputs the emission map (opaque).
- Presets: documented_defaults, fast_prism, wide_spectrum, static_rings, pastel, infrared, add_bloom, alpha_rainbow.
- Output premultiplied RGBA8, same dimensions. Cost: prep + two RGBA 5-tap blur passes (20 bilinear taps each) + shader (3 cos calls); constant fuel, no noise. Clean-room approximations; fuel not render-verified in this authoring pass.
