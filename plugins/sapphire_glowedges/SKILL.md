---
name: mainfx-sapphire-glowedges
description: mainfx-sapphire-glowedges usage notes for the NinoCut MainFX suite.
---

# GlowEdges

Use `com.themikudev.mainfx.sapphire_glowedges` (GlowEdges) to turn edges in the source into colored glows that are independent of the source colors. Clean-room remake of Sapphire 2027 GlowEdges.

Key controls:
- `glow_brightness` (default 2, 0 = no glow), `glow_color` (default `#ffffff`), `glow_width` (default 0.224; sigma base = glow_width * 0.25 * max(width, height) px; zero width still enhances edges).
- `width_x` / `width_y` (0 = vertical-only / horizontal-only) and `width_red` / `width_green` / `width_blue` (defaults 1 / 1.2 / 1.4; unequal widths vary glow color with distance). `subpixel` (default on) keeps fractional tap offsets.
- Edge controls: `edges_threshold` (default 0.5, removes less sharp edges), `edges_brightness` (default 1), `edges_smooth` (kernel spacing 1 + value px).
- `show`: `Result` (default) or `Edges` (edge image only). `combine`: `Mult`, `Add`, `Screen` (default), `Difference`, `Overlay`.
- `affect_alpha` (default 1) adds glow brightness to output alpha; `glow_from_alpha` (0..1) switches RGB edges to alpha edges; `glow_under_source` (0..1): 0 = glow combined on top of the Source/Background base image (default); 1 = Source composited over the glow layer (over the Background if supplied).
- `light_bg` (0..1): blends to `base + light_bg * glow * (0.25 + 0.75 * base)`; at 1 Combine is ignored.
- `source_opacity`, `bg_brightness`, `opacity` (`Normal`, `All Opaque`, `As Premult`), `invert_matte`, `expand_borders`.
- Optional inputs: `background` (`--effect-input background=bg.png`) is composited behind Source (scaled by `bg_brightness`) as the base the glow combines with; `matte` (`--effect-input matte=matte.png`) multiplies source RGB/alpha before edges are extracted (use opaque PNGs; omitted matte acts as white, invert_matte flips it).

Presets: `classic_screen`, `crisp_neon`, `chromatic_halo`, `edges_only`, `gold_add`, `mult_soft`, `overlay_soft`, `light_background`, `vertical_streak`.

Tips:
- For thin lines or text, edges are detected on every side, so small objects glow as strongly as large ones.
- Animate `glow_width` with `subpixel` on for smooth growth; use `edges_only` to tune threshold/brightness first.
- Output is premultiplied RGBA8 at source dimensions.
