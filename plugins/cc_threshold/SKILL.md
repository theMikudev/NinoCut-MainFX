---
name: mainfx-cc-threshold
description: mainfx-cc-threshold usage notes for the NinoCut MainFX suite.
---

# CC Threshold

Use `com.themikudev.mainfx.cc_threshold` to threshold by Luminance, RGB, Saturation or Alpha. `threshold` is normalized 0..1 (default 0.5), `invert` flips the chosen channel first, and `blend_with_original` (0..100) mixes back toward the source. Alpha mode thresholds opacity; other modes preserve alpha.
