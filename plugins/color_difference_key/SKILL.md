---
name: mainfx-color-difference-key
description: mainfx-color-difference-key usage notes for the NinoCut MainFX suite.
---

# Color Difference Key

Use `com.themikudev.mainfx.color_difference_key` for two-matte closed-form color-difference keying.

- Controls: key_color (#0000ff), color_a (#00ff00, screen/matte color for Partial A), color_b (#000000, background reference), color_matching_accuracy (Faster, More Accurate), view (Final Output, Matte, Partial A, Partial B), matte_in_black / matte_in_white / matte_out_black / matte_out_white (0..1), gamma (0.1..10, t^(1/gamma)), invert_matte.
- Formula: Raw B = clamp(d(pixel,key)/d(color_b,key),0,1); Raw A = clamp(d(pixel,color_a)/d(color_b,color_a),0,1) (Faster = RGB Euclidean; More Accurate = Rec.709 weighted). Each raw matte -> in levels -> gamma -> out levels = Partial A/B. Final matte = A*B; Invert Matte -> 1-A*B. Final Output premultiplies straight RGB by source_alpha*final_matte; Matte/Partial A/Partial B output opaque grayscale.
- Limits: AE eyedroppers/matte thumbnails not implemented; one shared level set for both partial mattes; four single-image views. Defaults above are NinoCut choices.
- Presets: blue_screen, green_screen, soft_edges, more_accurate_green, matte_view, partial_a_view, partial_b_view, invert_matte.
- No extra inputs; rgba8, same dimensions.
