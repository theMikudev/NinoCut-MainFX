---
name: mainfx-sapphire-edgesindirection
description: mainfx-sapphire-edgesindirection usage notes for the NinoCut MainFX suite.
---

# EdgesInDirection

Use `com.themikudev.mainfx.sapphire_edgesindirection` (Sapphire 2027 EdgesInDirection, clean-room remake) to keep edges perpendicular to a chosen direction.

- **Direction:** `direction` vec2 default [0.389, 0.361] in image coordinates (X right, Y down); edges whose gradient normal aligns with Direction respond. [1,0] selects vertical edges, [0,1] horizontal edges. Zero vector gives zero projection (Offset Color only). `bidirectional` false (default) keeps only positive projection; true treats both sides equally.
- **Smoothing:** `edge_smooth` (0..4, default 0.0224; reach `max(1, 1 + edge_smooth * min(W,H))` px), `subpixel_smooth` (default true: fractional bilinear reach; false: rounded nearest reach).
- **Look:** `brightness` (0..10, default 1) -> `saturation` (-2..10, default 1; 0 = mono) around Rec.709 luma -> additive `offset_color` ([0,0,0] default; gray e.g. [0.25,0.25,0.25] reveals the suppressed darker edge side).
- **Opacity:** Normal (default), All Opaque (alpha 1), As Premult (stored RGB detection, clamped to alpha).
- **Mask:** enable `use_mask` with `--effect-input mask=<image>`; `mask_use` Luma/Alpha, `blur_mask` (default 0.05, 0..4, 5-tap cross), `invert_mask`. White = effect, black = source; missing mask = black.
- **Show Direction:** compatibility bool default true; host-widget toggle only, no pixel effect in NinoCut.
- **Presets:** `directional_default`, `bidirectional_soft`, `vertical_edges_mono`, `horizontal_edges_mono`, `diagonal_neon`, `chalk_outline`, `masked_alpha_direction` (needs mask input).
- **Limits:** RGBA8 premultiplied, same dimensions. Clean-room 4-tap diagonal RGB gradient stencil + directional projection; caps edge_smooth/blur_mask 0..4, brightness 0..10. Fuel: 12 RGB + up to 4 alpha reads, optional mask 5/15 reads; no loops, under SDK 1.8.0 fuel.
