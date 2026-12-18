---
name: mainfx-advanced-spill-suppressor
description: mainfx-advanced-spill-suppressor usage notes for the NinoCut MainFX suite.
---

# Advanced Spill Suppressor

Use `com.themikudev.mainfx.advanced_spill_suppressor` after keying to remove key-color spill from a keyed foreground (alpha unchanged). Parameters: `method` (`Standard` auto-detects the dominant key channel and clamps it; `Ultra` removes the key-hue chroma projection for arbitrary colors while preserving luma), `key_color` (default #00ff00), and `color_space` (Rec.709 default, Rec.601; Ultra only). Presets: standard_green, standard_blue, ultra_green, ultra_blue, ultra_green_rec601, ultra_custom_cyan. Use Standard for quick green/blue primary keys; use Ultra for non-primary or high-quality edges.
