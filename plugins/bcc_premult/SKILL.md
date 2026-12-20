---
name: mainfx-bcc-premult
description: mainfx-bcc-premult usage notes for the NinoCut MainFX suite.
---

# BCC Premult

Use `com.themikudev.mainfx.bcc_premult` (clean-room BCC Premult) to store a chosen color in the RGB channels of fully transparent pixels so later blurs, scales or resamplers pull a controlled color into edges.

- `premult_with_color` (color, default `#000000`): fill color for RGB where alpha <= 0.0001. Alpha is preserved. Pixels with any opacity are unchanged. The color's alpha component is ignored.
- Because output is premultiplied RGBA8, non-zero RGB under alpha 0 only matters to subsequent spatial operations or raw RGBA inspection; normal alpha-over ignores it. Black is neutral.
- No extra inputs. Single branch, no neighbor taps or loops; negligible fuel.
- Presets: `black_premult`, `white_premult`, `gray_premult`, `green_premult`, `blue_premult`, `warm_premult`.
- Example: `--effect-preset white_premult` before a blur or scale to reduce black edge fringing; `--effect-params '{"premult_with_color":"#00ff00"}' --effect-input ...` is not needed (no inputs).
