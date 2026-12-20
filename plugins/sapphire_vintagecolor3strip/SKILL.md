---
name: mainfx-sapphire-vintagecolor3strip
description: mainfx-sapphire-vintagecolor3strip usage notes for the NinoCut MainFX suite.
---

# VintageColor3Strip

Clean-room Sapphire 2027 VintageColor3Strip remake (`S_VintageColor3Strip`): 1935-1955 three-strip Technicolor-style color from a narrow-band Pure Colors separation, a green-record key layer, subtractive print and complementary masks, with Amount, grain, Brightness, Tint, Saturation, Offset Darks, Show mattes and an optional mask input.

Recommended settings:
- Start with `--effect-preset documented_defaults`, `historical_key_1939` (0.5 key layer for the historically accurate pre-1945 look; darkens the print), `vibrant_dye`, `faded_print` or `grainy_technicolor`.
- Key Layer Density 0..2: 0.1 is the modern default; 0.5 adds the old black-and-white green-record duplicate (more contrast, lower brightness); 0 disables the key.
- Amount > 1 oversaturates, 0 returns the source. Brightness and Tint (RGB multiplier) shape the print; Saturation -2..10; Offset Darks -8..2 adds gray weighted by (1 - luma)^2 (negative crushes darks).
- Show modes: `Pure Colors` (sharpened RGB separation matte) and `Complementary Masks` (1 - pure channel absorption matte) are opaque diagnostic views and skip grading/mask.
- Grain Amp 0 disables grain; Grain Blur 0..1 mixes toward a coarser grain field; grain changes every frame (no seed control).
- Mask blend: set `use_mask` true and pass `--effect-input mask=<png>`; `mask_use` Luma/Alpha, `blur_mask`, `invert_mask`. Output is premultiplied RGBA8, same dimensions.
