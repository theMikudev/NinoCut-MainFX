---
name: mainfx-matte-choker
description: mainfx-matte-choker usage notes for the NinoCut MainFX suite.
---

# Matte Choker

Use `com.themikudev.mainfx.matte_choker` to clean up a matte by repeated spread/choke cycles.

- Controls: stage 1 geometric_softness (0..10 px, default 2), choke (-10..10 px, default 1; positive chokes, negative spreads), gray_level_softness (0..100%, default 50); stage 2 geometric_softness_2 (default 2), choke_2 (default -1), gray_level_softness_2 (default 50); iterations (1..5, default 2); view (Final Output, Matte; default Final Output).
- Formula per stage: blur = 0.36*center + 0.16*(4 axis neighbours at radius geo px, bilinear clamped; center only if geo < 0.5); lev = clamp(0.5 + choke/(4*max(geo,1)), 0, 1); lo = clamp(lev - 0.5*gray/100, 0, 1); hi = clamp(lev + 0.5*gray/100, 0, 1); out = hi > lo + 0.0001 ? clamp((blur - lo)/(hi - lo), 0, 1) : (blur > lev ? 1 : 0). Uniform black/white always stay 0/1. Gray 0% = hard step, Gray 100% + choke 0 = alpha blur. One iteration = stage 1 then stage 2.
- Pipeline/caps: 7 rgba32f passes + shader. Iterations 1..4 use one 5-tap bilinear pass per stage (final stage in shader). Iterations 5 fuses cycles 4 and 5 into 25-tap nearest-neighbor passes (integer radius max(1, round(geo))) to fit 8 slots and 200M fuel. All presets pass at 64x64; at 128x128 Iterations 1..2 pass while Iterations 3..5 exceed the 200M fuel budget. Typical hole fill: choke negative in stage 1, positive in stage 2.
- Final Output: straight RGB premultiplied by adjusted matte, alpha = matte (spread regions over alpha 0 source have black RGB). Matte view: opaque grayscale.
- Presets: light_cleanup, fill_holes, alpha_blur, matte_view_fill, spread_only, four_iterations, five_iterations_heavy, choke_hard_matte.
- No extra inputs; rgba8, same dimensions.
