---
name: mainfx-threshold
description: mainfx-threshold usage notes for the NinoCut MainFX suite.
---

# Threshold

Use com.themikudev.mainfx.threshold to turn an image into premultiplied black/white using a 0..255 Rec.709 luminance threshold. level defaults to 127; pixels at or above become white, others black. Alpha is unchanged. Presets: mid, dark_key, bright_key.
