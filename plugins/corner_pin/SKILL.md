---
name: mainfx-corner-pin
description: mainfx-corner-pin usage notes for the NinoCut MainFX suite.
---

# Corner Pin

Use `com.themikudev.mainfx.corner_pin` to map the image into a quadrilateral. Set `upper_left`, `upper_right`, `lower_left`, `lower_right` as normalized vec2 output positions (defaults are the unit square); everything is keyframeable. Bilinear sampling, transparent outside the quad. Presets: identity, keystone, skew, mirrored.
