---
name: mainfx-bezier-warp
description: mainfx-bezier-warp usage notes for the NinoCut MainFX suite.
---

# Bezier Warp

Use `com.themikudev.mainfx.bezier_warp` to reshape a layer with four cubic Bezier boundary segments. All 12 control points are normalized vec2 params (0..1 = layer bounds, values outside 0..1 allowed for overshoot): four vertices `top_left`, `top_right`, `bottom_right`, `bottom_left` plus eight tangent handles `top_left_out`, `top_right_in` (top edge), `top_right_out`, `bottom_right_in` (right edge), `bottom_right_out`, `bottom_left_in` (bottom edge), `bottom_left_out`, `top_left_in` (left edge). NinoCut blends the four boundary curves with a transfinite Coons patch, inverts `S(u,v)=p` with 6 fixed analytic-Jacobian Newton steps, and takes one bilinear premultiplied RGBA sample; pixels outside the unit square or not resolved are transparent. Deterministic approximation, not Adobe's internal algorithm; no antialiasing/high-quality supersampling. Presets: identity, flag_wave, pillow, pinch, curved_label.
