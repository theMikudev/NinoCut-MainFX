---
name: mainfx-minimax
description: mainfx-minimax usage notes for the NinoCut MainFX suite.
---

# Minimax

Use `com.themikudev.mainfx.minimax` to shrink (Minimum) or expand (Maximum) per-channel values including alpha, e.g. to erode/dilate mattes.

- Controls: operation (Minimum, Maximum, Minimum Then Maximum, Maximum Then Minimum), direction (Horizontal & Vertical, Horizontal, Vertical), radius (int 0..10, default 1).
- Formula: separable per-axis min/max passes along the chosen axis with bilinear sampling; out-of-frame taps are skipped. Single operations use step = max(1, radius/4) -> at most 9 taps per axis pass (18 taps per channel per pixel for H&V). Sequential modes add a second min/max stage using step = max(1, radius/2) -> at most 5 taps per axis pass x 4 axis passes = 20 taps per channel per pixel (80 bilinear taps per RGBA pixel). Radius cap 0..10 keeps all combinations inside the 200M fuel budget at 64x64.
- NinoCut caps radius at 10 for fuel safety and uses NinoCut defaults (Minimum, Horizontal & Vertical, radius 1); Adobe does not document Minimax defaults/ranges.
- Presets: erode_1, dilate_1, open_2, close_2, horizontal_min_3, vertical_max_4.
- No extra inputs. Output is rgba8, same dimensions.
