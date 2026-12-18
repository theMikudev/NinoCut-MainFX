---
name: mainfx-spill-suppressor
description: mainfx-spill-suppressor usage notes for the NinoCut MainFX suite.
---

# Spill Suppressor

Use `com.themikudev.mainfx.spill_suppressor` after keying to remove key-color contamination without changing alpha. Parameters: `color_to_suppress` (color, default #00ff00), `color_accuracy` (`Faster` clamps the dominant primary channel to the larger of the other two; `Better` removes the key-hue chroma projection for arbitrary colors), `suppression` (0..2, default 1.0), and `color_space` (Rec.709 default, Rec.601; used by Better). Presets: green_screen_faster, blue_screen_faster, red_screen_faster, green_screen_better, custom_cyan_better, strong_suppression. For classic green/blue screens use Faster at 1.0; for non-primary keys switch to Better.
