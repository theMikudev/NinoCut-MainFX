---
name: mainfx-sapphire-gradientradial
description: mainfx-sapphire-gradientradial usage notes for the NinoCut MainFX suite.
---

# GradientRadial

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_gradientradial` ("GradientRadial") for smooth elliptical radial gradients.

- Use it for radial color fills, vignettes, spotlights and gradient overlays. `source` is the current layer (Background clip); `matte` is an optional mask input.
- Defaults (Sapphire docs): Center [0,0] = frame center offset, Inner Radius 0.14, Outer Radius 1, Rel Width 1, Rel Height 0.75, Inner Color #ffffff, Outer Color #000000, Combine Grad Only, Output Opacity Copy From Input. A default render yields a white-to-black ellipse on 64x64.
- Common presets: `classic_radial`, `sunset_glow`, `ocean_depth`, `vignette_dark`, `spotlight_add` (Add), `multiply_ellipse` (Mult, rotated), `screen_bloom`, `difference_orbit`, `overlay_fill`, `masked_ring` (needs matte), `premult_hue`, `opaque_swap`.
- Center is a normalized offset from frame center in frame-width units ([0,0] = center). Inner/Outer radii are frame-width fractions. Rel Width/Height scale the ellipse axes; Rotate is clockwise degrees.
- Mid stops sit at 25%/50%/75% of the ramp when `mid_color*_enable` is true; otherwise they fall back to the linear inner/outer mix. `swap_colors` swaps Inner and Outer only. `smooth_curve` blends toward a smoothstep S-curve.
- `add_noise` 1.0 adds deterministic +/-0.5 LSB 8-bit dither (good for debanding gradients); larger values give visible grain.
- Combine modes: Grad Only, Mult, Add, Screen, Difference, Overlay. Grad Only ignores the source color but still copies source alpha (Output Opacity Copy From Input), so it fills the layer's alpha shape with the gradient.
- To use the matte input, set `use_mask` true and pass `--effect-input matte=<image.png>`; white matte uses the effect, black uses the source. `mask_use` selects Luma (Rec.709 of matte RGB) or Alpha; `blur_mask` gives a 5-tap Gaussian-like soft edge (sigma = blur_mask * min(w,h) * 0.5 px); `invert_mask` flips it. Missing matte samples as 0, so leave `use_mask` off without an input.
- Output alpha: Copy From Input copies source alpha and premultiplies (Normal); All Opaque sets alpha 1. Input Opacity All Opaque treats the source as opaque; As Premult combines stored premultiplied RGB without re-premultiplication.
- All parameters except keyframing constraints of the host are animatable where the manifest marks them animatable (bools/enums are static); use presets as starting points and \(--effect-params\) JSON for overrides.

CLI example:
```pwsh
ninocut render start project.json --output out.png --frame 0 \
  --effect-plugin com.themikudev.mainfx.sapphire_gradientradial \
  --effect-preset sunset_glow --session-id <ID> --json
```
