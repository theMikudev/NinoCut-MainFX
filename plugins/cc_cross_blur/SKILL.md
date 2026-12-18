---
name: mainfx-cc-cross-blur
description: mainfx-cc-cross-blur usage notes for the NinoCut MainFX suite.
---

# CC Cross Blur

Use `com.themikudev.mainfx.cc_cross_blur` for independent horizontal and vertical blur plus transfer-mode compositing with the source. Parameters: `radius_x` and `radius_y` (0..100 px, sigma = radius/2, 5-tap Gaussian per axis; set one to 0 for single-axis blur), `transfer_mode` (Blend, Add, Screen, Multiply, Lighten, Darken; Blend outputs the blurred result), and `repeat_edge_pixels` (true clamps edges; false fades borders). Alpha is blurred with RGB premultiplied; non-Blend modes blend straight colors and apply blurred alpha. Presets: soft_blur, horizontal_motion, vertical_soften, dream_screen, soft_multiply, add_bloom, edge_fade_darken. Animate radii with linear/ease keyframes for rack-focus or smear looks.
