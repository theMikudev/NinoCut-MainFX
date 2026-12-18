---
name: mainfx-refine-soft-matte
description: mainfx-refine-soft-matte usage notes for the NinoCut MainFX suite.
---

# Refine Soft Matte

Use `com.themikudev.mainfx.refine_soft_matte` to refine soft/keyed mattes across a constant-width band around the alpha boundary: keying cleanup, soft hair/motion-blur edges, temporal chatter stability and edge-colour decontamination.

## Controls and formulas

- `smooth` (0..10 px, default 0) then `feather` (0..20 px, default 0.0): each a separable 3-tap Gaussian alpha blur (taps 0, +/-r; weights 1, e^-0.5, e^-0.5).
- `more_motion_blur` (default off) + `motion_blur_length` (6 px) + `motion_blur_angle` (0 deg): 5-tap directional box blur of the matte.
- Edge region: probe radius R = clamp(1 + feather + smooth + additional_edge_radius, 1, 36); 4 axis probes of the matte field; region = max(smoothstep(0.02,0.25,range), 4*B*(1-B)*smoothstep(0.004,0.03,range)).
- `shift_edge` (-100..100%, default 0): sample matte shifted along gradient normal by shift/100*10 px; positive expands, negative contracts. `contrast` (-100..100, 0): gain 1+c/50 (c>=0) or max(0.05, 1+c/100) around 0.5.
- `calculate_edge_details` (default off): adds high-pass detail `(src_a - base) * (1 + 4*base*(1-base))` back to preserve soft/hair detail.
- `chatter_reduction` enum Off / More Detailed / Smoother (Slower) plus `reduce_chatter` (default 50%): neighbour weight w = 0.5*(reduce_chatter/100)*(0.6 or 1.0), blended with raw previous/next-frame mattes (ignored when unavailable). Needs optional `previous`/`next` frame inputs.
- `decontaminate_edge_colors`, `decontamination_amount` (100%), `extend_where_smoothed`, `increase_radius` (0..20 px), `view_map`: map M = amount * clamp(6*A*(1-A),0,1) * region; 4-tap axis ring radius clamp(max(1, feather+smooth+mb_len/4)+increase_radius, 1, 40) gives alpha-squared foreground colour, mixed by M. Extend adds `(1-M)*w*move` when chatter is active.
- `view_edge_region`: opaque matte preview with yellow band (r=1, g=0.85, b=0, band=region*0.85). `view_map`: opaque grayscale (M,M,M,1). Normal output is premultiplied RGBA8 (rgb = straight*A, alpha = A).

## Presets

`soft_hair`, `green_screen_clean`, `motion_blur_keep`, `chatter_stable`, `detail_preserve`, `view_clean_map`, `view_edge_band`.

## Limits

Undocumented AE ranges/formulas are clean-room choices (3-tap blur, 10 px max shift, region probe model, mode weights 0.6/1.0, explicit angle/length motion blur, 4-tap ring decontamination, yellow band preview). Fixed-bound loops, typical ~13-25 taps/px, fully enabled up to ~40 channel-samples/px, inside the 200M fuel budget. Output rgba8, same dimensions.
