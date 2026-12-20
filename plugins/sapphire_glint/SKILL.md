---
name: mainfx-sapphire-glint
description: mainfx-sapphire-glint usage notes for the NinoCut MainFX suite.
---

# Glint

Clean-room Sapphire 2027 Glint remake (`S_Glint`): star-shaped glints on bright source areas. Optional inputs: `background` (image combined with the glints) and `matte` (scales source highlight colors/brightness before glints are generated).

Recommended settings:
- Start with `--effect-preset documented_defaults` (Size 2, Threshold 0.7, Size RGB 0.5/1/1.5). Stylized presets: `classic_star`, `anamorphic_streak` (horizontal streak), `cool_diamond`, `warm_star`, `soft_bloom_glint`, `subtle_sparkle`, `alpha_glints`.
- Threshold 0.6-0.9 limits glints to bright spots; Threshold Add Color raises the threshold on a chosen color; Threshold Blur (0..1) and Blur Glint (0..1) soften the highlight buffer via ramp widening and a 5-tap cross blur.
- Size scales all rays (base axis length = min(w,h) * 0.045 * Size * axis size px); Size X/Y/Diag1/Diag2 scale individual axes, and Brightness X/Y/Diag1/Diag2 scale per-axis ray brightness. Size 0 removes rays but keeps the center bloom; use Brightness 0 for a pure pass-through.
- Size Red/Green/Blue scale ray length per RGB channel (defaults 0.5/1/1.5) so glint colors vary along rays; set equal for color-uniform glints. Swap Diagonals swaps the two diagonal parameter sets.
- Grade with Scale Colors and Hue Shift (-1..1 revolutions); Brightness 0..20 scales all glints.
- Glint From Alpha 1 builds gray glints from alpha; Affect Alpha adds glint opacity to output alpha. Glint Under Source puts glints beneath the source layer; Source Opacity + Background + Bg Brightness control base compositing.
- Matte: `--effect-input matte=<png>` with Matte Type Luma/Color/Alpha and Invert Matte. Background: `--effect-input background=<png>`. Output is premultiplied RGBA8, same dimensions. Clean-room approximation: rays are gathered with two radial taps per side and axis (near 0.45x, far 1.0x), producing elongated four-axis glint lobes rather than Sapphire's private style-profile rays.
