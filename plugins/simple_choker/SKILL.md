---
name: mainfx-simple-choker
description: mainfx-simple-choker usage notes for the NinoCut MainFX suite.
---

# Simple Choker

Use `com.themikudev.mainfx.simple_choker` to choke (shrink) or spread (expand) the alpha matte in small pixel increments.

- Controls: choke_matte (-10..10 px, default 0; positive chokes/erodes, negative spreads/dilates), view (Final Output, Matte).
- Formula: separable horizontal then vertical alpha min (positive) or max (negative) morphology; step = max(1, |choke|/5), at most 11 alpha taps per axis pass = 22 alpha taps per pixel; bilinear sampling, edge clamp.
- Final Output preserves straight RGB and premultiplies by source_alpha * matte; Matte outputs opaque grayscale (matte, matte, matte, 1).
- Presets: choke_1, choke_3, spread_2, soft_spread_5, matte_view.
- No extra inputs. Output is rgba8, same dimensions.
