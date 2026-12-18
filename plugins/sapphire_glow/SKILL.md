---
name: mainfx-sapphire-glow
description: mainfx-sapphire-glow usage notes for the NinoCut MainFX suite.
---

# Glow

Clean-room Sapphire 2027 Glow remake (plug-in identifier `S_Glow`). Use for bright-source blooming, soft light halos, anamorphic color falloff and atmospheric glow. Optional inputs: `background` (combine target; defaults to Source) and `matte` (scales source glow colors before glow generation; supports color mattes and Invert Matte).

Recommended settings:
- Start with `--effect-preset classic_screen` or `soft_bloom` for balanced bloom; `warm_neon` and `anamorphic_blue` for stylized light.
- Threshold 0.3-0.6 restricts glow to bright areas; Threshold 0.1-0.25 gives broad glow. Threshold Add Color raises the threshold on matching colors.
- Glow Width 0.2-0.6 is a good range; Width X/Y set horizontal vs vertical only (0 disables that axis); Width Red/Green/Blue change color falloff with distance. Defaults 1 / 1.2 / 1.4 give cooler outer falloff.
- Brightness 1.5-2.5, Color for tinting; Combine default Screen, or Add for stronger neon. Source Opacity + Background + Light Background or Glow Under Source reveal background interplay; Bg Brightness scales a supplied background.
- Glow From Alpha 1 makes grayscale glow from alpha (often brighter); intermediate values blend with RGB. `threshold_view` shows the thresholded glow source. Animation-friendly controls include Brightness, Glow Width, widths, Threshold and the mix controls; Subpixel keeps width animation smooth.
- If background or matte is supplied, pass `--effect-input background=...` / `--effect-input matte=...`. Output is premultiplied RGBA; Affect Alpha controls glow opacity, and Expand Borders only approximates transparent padding without changing dimensions.
