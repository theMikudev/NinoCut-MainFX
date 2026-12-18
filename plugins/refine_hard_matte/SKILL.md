---
name: mainfx-refine-hard-matte
description: mainfx-refine-hard-matte usage notes for the NinoCut MainFX suite.
---

# Refine Hard Matte

Use `com.themikudev.mainfx.refine_hard_matte` to refine hard mattes/keyed edges: feather, edge contrast, inward/outward edge shift, temporal chatter reduction, directional motion blur, edge-colour decontamination and decontamination-map preview.

## Controls and formulas

- `feather` (0..20 px, default 2.0): separable 5-tap Gaussian blur of alpha (step max(1, feather/2), sigma = feather); 10 alpha taps.
- `contrast` (-100..100, default 0): `A = clamp(0.5 + (a - 0.5)*gain, 0, 1)`, gain `1 + c/50` (c>=0) or `max(0.05, 1 + c/100)` (c<0).
- `shift_edge` (-100..100%, default 0): sample the alpha field shifted along its gradient normal by `shift_edge/100 * 10` px; positive expands, negative contracts.
- `reduce_chatter` (0..100%, default 50%): blends refined matte with raw previous/next-frame mattes (weight w = 0.5*chatter/100 total; 0 = current frame only). Unavailable neighbours (single frame, boundaries) are ignored. Uses optional `previous`/`next` frame inputs.
- `use_motion_blur` (default off) + `motion_blur_length` (default 6 px) + `motion_blur_angle` (default 0 deg): 5-tap directional box blur of the feathered matte (clean-room substitute for AE motion vectors).
- `decontaminate_edge_colors` (default off), `decontamination_amount` (default 100%), `extend_where_smoothed`, `increase_decontamination_radius` (0..20 px), `view_decontamination_map`: strength `M = amount * clamp(6*A*(1-A),0,1)`; 4-tap axis ring of radius `clamp(max(1, feather + mb_len/4) + increase_radius, 1, 40)` gives the alpha-squared-weighted foreground colour, mixed by M. Extend Where Smoothed boosts M at pixels where neighbour mattes differ (only when reduce_chatter > 0). View map outputs opaque grayscale `(M,M,M,1)`.
- Output premultiplied RGBA8: `rgb = straight * A`, `alpha = A`. No image inputs required beyond `source`.

## Presets

`soft_edge`, `crisp_edge`, `expand_matte`, `decontaminate`, `chatter_stable`, `motion_blur_edge`, `clean_map_view`.

## Limits

Undocumented AE ranges/formulas are clean-room choices (10 px max shift, 0.5 max neighbour weight, 4-tap ring decontamination, explicit angle/length motion blur). Loops are fixed-bound; default render ~15-19 bilinear taps/px, fully enabled up to ~40 channel-samples/px, capped for the 200M fuel budget. Output rgba8, same dimensions.
