---
name: mainfx-cc-slant
description: mainfx-cc-slant usage notes for the NinoCut MainFX suite.
---

# CC Slant

Use `com.themikudev.mainfx.cc_slant` to tilt/skew a layer around a baseline. `slant` -400..400 (positive leans right, 100 = 90 degrees, beyond +/-100 flips when `stretching` is false); `stretching` keeps full height instead of scaling by cos(theta); `height` is vertical % (negative mirrors); `floor` is normalized vec2 (only Y used, default [0.5,1]); `set_color` + `color` make a solid matte keeping warped alpha. Bilinear clamped sampling, transparent outside source bounds. Presets: identity, lean_right, lean_left, stretched, flipped, matte_shadow.
