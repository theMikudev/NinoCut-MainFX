---
name: mainfx-sapphire-gloworthicon
description: mainfx-sapphire-gloworthicon usage notes for the NinoCut MainFX suite.
---

# GlowOrthicon

Use `com.themikudev.mainfx.sapphire_gloworthicon` (catalog `fx-sapphire-gloworthicon`) for a clean-room Sapphire 2027 GlowOrthicon (S_GlowOrthicon) effect.

- Defaults: Darkness 1, Color #000000, Threshold 0.7, Threshold Add Color #000000, Darks Width 0.224, Protect Width 0.1, Protect Amount 1, Width X/Y 1, Subpixel on, Glow From Alpha 0, Glow Under Source 0, Source Opacity 1, Bg Brightness 1, Show Result, Invert Matte off, Opacity Normal, Show Darks Width on (inert UI toggle).
- Emission (go_prep): bright areas above Threshold emit: weight e = clamp((maxChannel(sourceRGB) - te) / max(1 - min(te,1), 0.001), 0, 1), te = Threshold + max(0, dot(sourceRGB, Threshold Add Color)); emission = mix(sourceRGB * matte * e_rgb, matteLuma * e_alpha, Glow From Alpha); pass alpha = e.
- Darks blur (go_dh, go_dv): 5-tap Gaussian at spacing = 0.25 * Darks Width * Width X/Y * max(w,h) px (Subpixel off rounds); blurs RGBA -> RGB = color*weight, alpha = density D.
- Protect blur (go_ph, go_pv): scalar 5-tap Gaussian of e at spacing = 0.25 * Protect Width * Width X/Y * max(w,h) px -> P.
- Shader: T = blurredRGB / max(D, 1e-5); layer color = T * Color (black by default = pure darkening); protected = clamp(P * Protect Amount, 0, 1); dk = clamp(D * Darkness * (1 - protected), 0, 1); dark layer premultiplied = layerColor * dk, alpha dk.
- Composite: base = Source (Source Opacity) over optional --effect-input background=<png> (Bg Brightness); Glow Under Source 0 = dark layer over base; 1 = Source over (dark layer over Background); intermediate blends. Opacity modes All Opaque / Normal / As Premult; All Opaque forces alpha 1.
- Show Threshold outputs the bright emission map (opaque). Optional matte scales emission colors (Invert Matte flips).
- Presets: documented_defaults, soft_vignette, hard_halo, wide_anamorphic, warm_dark_glow, source_tinted, under_source, threshold_preview.
- Output premultiplied RGBA8, same dimensions. Cost: 6 pass units (prep + 2 RGBA 5-tap darks blur passes + 2 scalar 5-tap protect blur passes + shader), constant fuel, no noise. Clean-room approximations; fuel not render-verified in this authoring pass.
