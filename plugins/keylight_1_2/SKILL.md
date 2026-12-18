---
name: mainfx-keylight-1-2
description: mainfx-keylight-1-2 usage notes for the NinoCut MainFX suite.
---

# Keylight (1.2)

Use `com.themikudev.mainfx.keylight_1_2` as a clean-room chroma keyer for green/blue/red screens. Documented controls: `screen_color` (Screen Colour, default #00b140) and `indeterminate_result` (full RGB output without Keylight spill suppression, for the Keylight -> Key Cleaner -> Advanced Spill Suppressor workflow).

- Other controls (NinoCut clean-room): `view` (Final Output / Screen Matte), `screen_gain` (100%), `screen_balance` (50), `key_tolerance` (0.20), `alpha_bias` (0), `clip_black` (0), `clip_white` (1), `despill_amount` (100%), `edge_color_correction` (50%), `screen_pre_blur` (0 px), `screen_shrink_grow` (0 px), `screen_softness` (0 px).
- Math: straight source S; K = screen_color; projection t = max(dot(S,K)/dot(K,K),0); residual R = S - tK; balance-weighted q = sqrt(R_d^2 + w1 R_first^2 + w2 R_second^2) with w1=1.5-b, w2=0.5+b; core = clamp(q/key_tolerance,0,1)*screen_gain/100; alpha bias; clip_black..clip_white remap; A = matte * source_alpha.
- Despill (unless indeterminate_result): dominant screen channel reduced toward min(dominant, neutral reference from the other two channels via screen_balance); extra edge despill = edge_color_correction * (1 - A). Output premultiplied RGBA, or opaque gray in Screen Matte view.
- Presets: green_screen, blue_screen, indeterminate_result, soft_edge_key, hard_key, heavy_despill, matte_view, blue_indeterminate.
- Limits: 1 shader, max 13 bilinear taps, fixed 3x3 morph/softness stencil, no masks/extra inputs, RGBA8 only. Presets other than the documented controls are clean-room approximations.
