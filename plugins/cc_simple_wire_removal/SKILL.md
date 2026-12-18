---
name: mainfx-cc-simple-wire-removal
description: mainfx-cc-simple-wire-removal usage notes for the NinoCut MainFX suite.
---

# CC Simple Wire Removal

Use `com.themikudev.mainfx.cc_simple_wire_removal` to remove one wire/rod along a two-point path.

- Controls: point_a / point_b (normalized vec2 0..1 across layer; defaults [0.25,0.5] and [0.75,0.5]), removal_style (Fade, Frame Offset, Displace, Displace Horizontal; default Fade), thickness (0..500 px, default 20; core width), slope (0..100, default 50; lower = softer edge, 100 = hard edge), mirror_blend (0..100, default 25; Displace styles only), frame_offset (-1..+1, default 0; Frame Offset style only, -1 previous frame, +1 next frame).
- Formula: dist = distance to closest point on segment A-B; hw = thickness/2; soft = (1-slope/100)*hw; weight = 1 for dist<=hw, linear falloff to 0 over soft px beyond hw. Fade scales premultiplied RGB and alpha by 1-weight. Frame Offset mixes prev/next frame pixels by weight (unavailable boundary frames sample 0). Displace mixes primary = closest+n*reach and mirror = closest-n*reach by mirror_blend/100, reach = max(hw+soft, 1). Displace Horizontal uses (x-reach,y) and (x+reach,y). Output = mix(source, replacement, weight).
- Caps/limits: frame_offset capped to -1..+1 (only immediate prev/next frames available; pass --effect-input previous=... / next=... manually if needed); thickness capped 500 px; one segment per instance.
- Presets: fade_horizontal_wire, fade_diagonal_wire, fade_soft_wide, frame_offset_previous, frame_offset_next, displace_vertical_wire, displace_diagonal_wire, displace_horizontal_vertical_wire, displace_horizontal_hard_edge.
- Extra inputs: previous (previous_frame), next (next_frame), optional; auto-filled in sequence renders. Output rgba8, same dimensions.
