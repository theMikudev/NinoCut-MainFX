---
name: mainfx-drop-shadow
description: mainfx-drop-shadow usage notes for the NinoCut MainFX suite.
---

# Drop Shadow

Use `com.themikudev.mainfx.drop_shadow` to add a directional alpha-based shadow. `shadow_color` (default #000000), `opacity` 0..100%, `direction` degrees (0 up, 90 right, 135 down-right), `distance` px, `softness` Gaussian sigma 0..50 px, `shadow_only` bool. Presets: classic, soft_glow_shadow, hard_offset.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0)
- Host limit: **200,000,000 WASM fuel per image effect call**, fixed per call (does not scale with resolution). A zero-sample passthrough fails above ~500k pixels, so full-frame 1920x1080/1080x1080 cannot run for any plugin (tracked in NinoCut issue #11, fuel scaling).
- Kernel: **5-tap** separable alpha Gaussian per axis for layers with width*height <= 10,000 pixels; **3-tap** per axis for larger layers (>10,000 pixels).
- Verified maximum square layer at softness 18: **224x224 ok; 256x256 fails** at 200M fuel. Larger layers — e.g. a 1100x178 card with padding 60 (~1220x298 target) — exceed the 200M fuel cap; use NinoCut's built-in `node effect add --type shadow` or a smaller padded region.
- `softness = 0` is cheaper (single-tap shadow alpha) but still subject to the host pixel-loop limit above.
- Output format `rgba8`, dimensions same; shadow is generated from source alpha only.
