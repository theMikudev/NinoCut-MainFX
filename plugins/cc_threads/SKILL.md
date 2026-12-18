---
name: mainfx-cc-threads
description: mainfx-cc-threads usage notes for the NinoCut MainFX suite.
---

# CC Threads

Use `com.themikudev.mainfx.cc_threads` to generate woven fabric, basket-weave, mesh and textile backgrounds or textures (no source pixels or extra inputs needed; full-frame opaque RGBA8).

Key controls:
- `width` / `height` (px, default 28): spacing of vertical warp and horizontal weft threads.
- `overlaps` (int 1..8, default 2, not animatable): over/under parity flips every Overlaps threads; 1 = plain checker weave, 2-3 = basket blocks, larger = long floats.
- `direction` (degrees, default 0) and `center` (vec2, default [0.5, 0.5]): rotation around Center and pattern origin.
- `coverage` 0..100 (default 80): covered cell area; 100 nearly closes gaps, 50 leaves half the cell as gap.
- `shadowing` 0..100 (default 60): ambient-occlusion shadow the top thread casts on threads/ground beneath.
- `texture` 0..100 (default 40): fiber striation + grain along threads and warm (warp) vs cool (weft) tint contrast.

Presets: `classic_weave`, `twill_diagonal`, `basket_weave`, `fine_silk`, `dramatic_shadow`, `loose_mesh`.

Tips:
- Animate `direction` for a rotating weave, or animate `coverage` from low to high for threads appearing to weave in; `overlaps` cannot be animated.
- Choose `width` / `height` of 12-36 px for 64-128 px test frames and proportionally larger for HD; asymmetric width/height gives a ribbed weave.
- Output is opaque RGBA8 at source dimensions; layer it over/under other footage with a separate Blending/composite effect if needed.
