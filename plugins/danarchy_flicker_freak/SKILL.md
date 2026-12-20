---
name: mainfx-danarchy-flicker-freak
description: Flicker Freak (danarchy_flicker_freak) usage notes for the NinoCut MainFX suite.
---

# Flicker Freak

Use `com.themikudev.mainfx.danarchy_flicker_freak` for Digital Anarchy-style horror strobe flicker: one visible frame followed by a randomized blackout of `freak_time` frames.

## Quick use

- Presets: `classic_horror`, `steady_strobe`, `chaos_strobe`, `no_mask_blackout`, `slow_bulb`.
- Params: `freak_time` (int, default 2, 0..120 frames), `random_freak` (float, default 50, 0..100%), `mask_mode` (Luminance Mask / No Mask), `increase_freaky` (float, default 50, 0..100%), `random_seed` (int, default 1, 0..99999).
- Inputs: implicit `source` only. Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Each cycle shows exactly 1 frame, then blacks out for `round(freak_time * (1 + (2*hash2(cycle,seed) - 1) * random_freak/100))` frames, clamped 1..120. `freak_time` 2 with `random_freak` 50 gives 1..3 frame blackouts. `freak_time` 0 early-outs to the source everywhere.
- The schedule is deterministic and periodic over 1024 frames (precomputed by pass `ff_build` into `FF_SCHED`), so random access is frame-addressable. Seed and timing changes restart the pattern at frame 0.
- On blackout frames, `mask_mode = No Mask` sets RGB to black while keeping alpha. `Luminance Mask` computes Rec.709 luma on straight RGB: `threshold = k*0.45`, `width = mix(0.55, 0.12, k)`, `keep = 1 - smoothstep(threshold, threshold+width, luma)`, `k = increase_freaky/100`. Dark pixels stay visible; bright pixels are cut to black. Raise `increase_freaky` to protect more shadow/midtone area and sharpen the mask transition.
- Clean-room approximation: the vendor publishes no manual, defaults, ranges or formulas. The 1024-frame hashed schedule, linear-threshold luma mask, caps (0..120 frames, 0..100%) and alpha-preserving premultiplied RGB are original choices.
- Fuel: pass `ff_build` runs its bounded 1024-slot loop only at pixel (0,0); every pixel reads one buffer slot, visible frames early-out with zero extra taps, blackout frames use only the already-loaded source pixel (no neighbor taps). Deterministic RGBA8, SDK 1.8.0.
