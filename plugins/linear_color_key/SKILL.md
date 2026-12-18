---
name: mainfx-linear-color-key
description: mainfx-linear-color-key usage notes for the NinoCut MainFX suite.
---

# Linear Color Key

Use `com.themikudev.mainfx.linear_color_key` for single-key-color linear keying.

- Controls: view (Final Output, Source Only, Matte Only), key_operation (Key Colors, Keep Colors), match_colors (RGB, Hue, Chroma), key_color (single color, default #00ff00), matching_tolerance (0..100, default 25; 0 = all opaque, 100 = all transparent), matching_softness (0..100, default 10; keep under 20 for typical edges).
- Formula: d normalized 0..1 (RGB Euclidean/sqrt(3); Hue = 2*shortest hue distance; Chroma = |source max-min - key max-min|). T=tol/100, S=soft/100; keep matte = 0 for d<=T else clamp((d-T)/(S*(1-T)),0,1) with hard step at S=0. Key Colors uses keep matte; Keep Colors uses 1-keep matte. Final Output premultiplies straight RGB by out_matte*source_alpha; Matte Only outputs opaque grayscale of out_matte.
- Limit: only one key color; the AE Plus/Minus eyedropper multi-color list is not supported. Adobe does not document exact formulas/defaults; defaults above are NinoCut choices.
- Presets: green_screen, blue_screen, hue_key, chroma_key, keep_colors, matte_only, source_only.
- No extra inputs. Output is rgba8, same dimensions.
