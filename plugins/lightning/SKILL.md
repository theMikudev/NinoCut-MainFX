---
name: mainfx-lightning
description: mainfx-lightning usage notes for the NinoCut MainFX suite.
---

# Lightning

Use `com.themikudev.mainfx.lightning` for the legacy After Effects Lightning look: animated bolts between two points, Jacob's Ladder arcs, treelike branching strikes and neon-edged lightning.

Key controls:
- `start` / `end` normalized vec2 (default [0.1, 0.8] -> [0.9, 0.2]).
- Shape: `segments` 2..20 (default 12), `amplitude` 0..100 (% of layer width, default 15), `detail_level` 0..8 (default 3) + `detail_amplitude` 0..1 (default 0.3).
- Branches: `branching` 0..1 (0 = none; up to 4 forks), `rebranching` 0..1 (up to 2 twigs), `branch_angle` (deg, default 35), `branch_seg_length` (fraction of average segment, default 0.6), `branch_segments` 0..6 (default 4), `branch_width` 0..1 (default 0.5).
- Glow: `width` 0.5..24 px total width, `core_width` 0.05..1 fraction filled with `inside_color`; the rim out to Width/2 fades from `outside_color`. `width_variation` 0..1 randomizes segment widths.
- Motion: `speed` 0..10 drives automatic time undulation; `stability` 0..1 scales bounce; `fixed_endpoint` keeps End fixed (off = end undulates); `pull_force` / `pull_direction` (deg, 90 = down) arc interior points; `random_seed` changes the pattern; `rerun_at_each_frame` regenerates a new bolt every frame.
- Composite: `opacity` 0..100%, `blending_mode` Add (default), Normal, Screen, Multiply, Overlay, Darken, Lighten, or None (bolt only on transparent).

Presets: `classic_bolt`, `jacobs_ladder`, `branching_tree`, `thick_neon`, `still_matte`, `horizon_strike`.

Tips:
- Use Add/Screen over footage; None for standalone transparent lightning.
- Caps: 20 segments, 4 forks, 6 branch segments, 2 rebranch twigs.
- For stills raise `detail_level`/`detail_amplitude`; for animation keep them near 2-3. Output is RGBA8 premultiplied at source dimensions.
