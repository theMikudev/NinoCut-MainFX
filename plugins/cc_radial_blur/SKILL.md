---
name: mainfx-cc-radial-blur
description: mainfx-cc-radial-blur usage notes for the NinoCut MainFX suite.
---

# CC Radial Blur

Use `com.themikudev.mainfx.cc_radial_blur` for zoom and rotation streaks around a point. Pick `blur_type`: Straight Zoom, Fading Zoom, Centered Zoom, Rotate, Scratch, or Rotate Fading. `amount` is signed pixels for zoom types and signed degrees for rotate types (positive = clockwise; Scratch is symmetric), `quality` is an int sample count 4..24 (default 12), and `center` is normalized 0..1 (default [0.5, 0.5]). `amount` = 0 is identity. Presets: straight_zoom, fading_zoom, centered_zoom, rotate_cw, rotate_ccw, scratch, rotate_fading, offcenter_zoom.
