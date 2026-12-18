---
name: mainfx-cc-power-pin
description: mainfx-cc-power-pin usage notes for the NinoCut MainFX suite.
---

# CC Power Pin

Use `com.themikudev.mainfx.cc_power_pin` for 4-corner projective/perspective layer mapping. Normalized vec2 pins `top_left`, `top_right`, `bottom_left`, `bottom_right` (defaults [0,0],[1,0],[0,1],[1,1]); `perspective` 0..100% (100 = closed-form inverse homography, 0 = bilinear inverse Newton fallback, blended between); `unstretch` reverses the pins by sampling the forward pin map; `expansion_top/left/right/bottom` -100..500% expand/shrink the pinning target area. Bilinear clamped source sampling, transparent outside 0..1 source coords. Presets: identity, keystone, keystone_flat, skew, tilted_card, expanded_pins, shrunk_target, unstretch_card.
