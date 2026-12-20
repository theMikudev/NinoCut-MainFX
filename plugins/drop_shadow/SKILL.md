---
name: mainfx-drop-shadow
description: mainfx-drop-shadow usage notes for the NinoCut MainFX suite.
---

# Drop Shadow

Use `com.themikudev.mainfx.drop_shadow` to add a directional alpha-based shadow. `shadow_color` (default #000000), `opacity` 0..100%, `direction` degrees (0 up, 90 right, 135 down-right), `distance` px, `softness` Gaussian sigma 0..50 px, `shadow_only` bool. Presets: classic, soft_glow_shadow, hard_offset.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1920x1080 = 2,000,000,000). Zero-sample passthroughs now pass full-frame 1920x1080, but the separable alpha-sampling kernel still exceeds the scaled budget at full-frame HD.
- **Verified failures with SDK/CLI 1.8.0:** default `drop_shadow` at 1920x1080 exhausts the 2B budget; `soft_glow_shadow` at 1920x1080 exhausts the 2B budget (MainFX issue #2, upstream NinoCut issue #20).
- Kernel: **5-tap** separable alpha Gaussian per axis for layers with width*height <= 10,000 pixels; **3-tap** per axis for larger layers (>10,000 pixels).
- SDK 1.7.0 verified maximum square layer at softness 18: **224x224 ok; 256x256 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0; larger layers (e.g. a 1100x178 card with padding 60, ~1220x298) still exhaust the budget — use NinoCut's built-in `node effect add --type shadow` or a smaller padded region.
- `softness = 0` uses a single-tap shadow alpha path (cheaper), but verified with SDK/CLI 1.8.0 it still exhausts the 2B budget at full-frame 1920x1080.
- Output format `rgba8`, dimensions same; shadow is generated from source alpha only.
