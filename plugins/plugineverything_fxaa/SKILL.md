---
name: mainfx-plugineverything-fxaa
description: FXAA (plugineverything_fxaa) usage notes for the NinoCut MainFX suite.
---

# FXAA

Use `com.themikudev.mainfx.plugineverything_fxaa` as a final post-process pass to soften jagged, stair-stepped edges in renders, motion trails (Echo / Cartoon Moblur smears), text and CG elements.

## Quick use

- Presets: `standard`, `subtle`, `strong`, `motion_trails`, `text_and_graphics`.
- Params: `strength` (float, default 100, 0..100%), `threshold` (float, default 10, 0..50%), `subpixel` (float, default 50, 0..100%). All three are animatable.
- Inputs: implicit `source` only; no extra inputs. Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Kernel (5 nearest taps): centre C plus N/S/W/E via `sample_*(0,-1)`, `(0,1)`, `(-1,0)`, `(1,0)` (clamped at edges). Per-pixel luma `L = 0.2126 R + 0.7152 G + 0.0722 B` on premultiplied RGB.
- Early-outs: `strength = 0` or local luma range `max - min <= threshold` (or range 0) returns the source untouched; zero blend weight also leaves it untouched.
- Edge step: `gx = lE - lW`, `gy = lS - lN`; the dominant gradient axis picks the blend pair (N/S when `|gy| > |gx|`, else E/W). Blend target is the 0.5 average of the two neighbours across that axis (RGB and alpha).
- Weight: `w = clamp(strength * ew * (0.35 + 0.65 * dir) * (1 - subpixel * dev^2), 0, 1)`, where `ew = (range - threshold) / range` ramps from 0 at threshold toward 1, `dir = max(|gx|,|gy|) / (|gx|+|gy|)` is 0.5 on 45-degree gradients and 1 on axis-aligned edges, and `dev = |Lc - mean(LN,LS,LE,LW)| / range` drives the Subpixel detail protection.
- Clean-room approximation: the vendor product page (FXAA v1.1) documents only that it applies Timothy Lottes' FXAA post-process to remove jagged edges and publishes no controls, defaults or ranges. This port is an original edge-directed 5-tap luma smoother, not Lottes' exact FXAA (no diagonal corner taps, no long edge search, no subpixel-aliasing term); Strength, Threshold, Subpixel and all presets are original. RGBA8 only, no 32 bpc.
- Fuel: 5 unique nearest texel taps per pixel (centre + 4 neighbours) and 5 luma dots; edge math only when range > threshold. No loops, no state, no extra passes; deterministic RGBA8, SDK 1.8.0.
