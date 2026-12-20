---
name: mainfx-sapphire-glowrings
description: mainfx-sapphire-glowrings usage notes for the NinoCut MainFX suite.
---

# GlowRings

Use `com.themikudev.mainfx.sapphire_glowrings` (catalog `fx-sapphire-glowrings`) for a clean-room Sapphire 2027 GlowRings (S_GlowRings) effect.

- Defaults: Brightness 1, Color #ffffff, Threshold 0, Threshold Add Color #000000, Glow Width 0.4, Width X/Y 1, Width Red 0.5, Width Green 0.75, Width Blue 1, Subpixel on, Thickness Red/Green/Blue 0.5, Show Result, Combine Screen, Affect Alpha 1, Glow From Alpha 0, Glow Under Source 0, Light Background 0, Source Opacity 1, Bg Brightness 1, Invert Matte off, Expand Borders off, Opacity Normal, Show Glow Width on (inert UI toggle).
- Emission (gk_prep): weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1) with te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)); Threshold 0 emits from every non-black area proportionally to brightness. Emission = mix(sourceRGB * matte * e_rgb, matteLuma * e_alpha, Glow From Alpha).
- Ring spread (gk_h, gk_v): per-channel 5-tap separable ring kernel; spacing = 0.25 * Glow Width * Width X/Y * Width R/G/B * max(w,h) px; Subpixel off rounds offsets; center weight = (1 - Thickness_c)/(1.4837319 + 1 - Thickness_c), outer taps k=+-1,+-2 = exp(-0.5k^2)/(1.4837319 + 1 - Thickness_c). Thickness 0 = Gaussian, Thickness 1 = hollow ring; Width R/G/B separate colors with distance.
- Expand Borders: off = clamped pass sampling (frame borders act as edges); on = mirrored sampling (glow continues across borders).
- Shader: glow = blurred * Brightness * Color; composite identical to the shared house composite (Combine, Light Background, Glow Under Source, Affect Alpha, Source Opacity, Bg Brightness, Opacity).
- Optional inputs: background / matte via --effect-input background=<png> / matte=<png>. Show Threshold outputs the emission map (opaque).
- Presets: documented_defaults, thin_triple, soft_orbs, anamorphic_rings, bold_rings, expand_borders_mirror, under_rings, threshold_preview.
- Output premultiplied RGBA8, same dimensions. Cost: prep + two 5-tap per-channel ring-kernel passes (<= 15 bilinear taps each) + shader; constant fuel, no noise. Clean-room approximations; fuel not render-verified in this authoring pass.
