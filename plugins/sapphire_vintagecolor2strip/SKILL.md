---
name: mainfx-sapphire-vintagecolor2strip
description: mainfx-sapphire-vintagecolor2strip usage notes for the NinoCut MainFX suite.
---

# VintageColor2Strip

Clean-room Sapphire 2027 VintageColor2Strip remake (`S_VintageColor2Strip`): 1920s two-strip color film look from red and blue-green filter exposures, red and cyan dyes, Amount, grain, colour correction, intermediate Show views and an optional mask input.

Recommended settings:
- Start with `--effect-preset documented_defaults` for the documented Sapphire look, `warm_two_strip` for a warmer richer print, `soft_pastel` for a faded look, or `grainy_print` for grain.
- Red Filter / Bluegreen Filter choose how the source splits into the two monochrome strip records; keep Red Filter around [1,0,0] and Bluegreen Filter around [0,1,0.5] for the classic red/green-cyan palette.
- Red Dye and Cyan Dye tint each strip; making Cyan Dye slightly greener warms the result. Amount > 1 oversaturates, 0 returns the source unchanged.
- Show modes `Red Strip`, `BlueGreen Strip`, `Red Dye`, `Cyan Dye` inspect intermediate stages; these diagnostic views are opaque and skip grading/mask.
- Brightness, Saturation (-2..10) and Offset Darks (-8..2; weighted by (1 - luma)^2) grade the recombined result.
- Grain Amp 0 disables grain; Grain Blur 0..1 mixes toward a coarser grain field (grain changes every frame; no seed control).
- Mask blend: set `use_mask` true and pass `--effect-input mask=<png>`; `mask_use` Luma/Alpha, `blur_mask`, `invert_mask`. Output is premultiplied RGBA8, same dimensions.
