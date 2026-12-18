---
name: mainfx-black-white
description: mainfx-black-white usage notes for the NinoCut MainFX suite.
---

# Black & White

Use `com.themikudev.mainfx.black_white` to convert color footage or graphics to controlled monochrome (AE "Black & White").

- Six color sliders (percent, -200..300, defaults 40/60/40/60/20/80) control how bright each hue family becomes: pure red at 100 turns white, at 0 turns black. Raise `reds` to brighten skin/reds, lower `blues` to darken skies.
- Enable `tint` with `tint_color` for a duotone-style black-to-tint ramp (e.g. sepia `#b0895c`).
- Presets: `default`, `high_contrast`, `red_filter`, `infrared`, `sepia_tint`.
- Example: `--effect-preset sepia_tint` or `--effect-params '{"reds":120,"yellows":110,"blues":40}'`.
- Alpha is preserved; output is grayscale (or tinted gray) in RGBA8. All sliders are animatable floats.
