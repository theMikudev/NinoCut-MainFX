---
name: mainfx-sapphire-dissolvetiles
description: mainfx-sapphire-dissolvetiles usage notes for the NinoCut MainFX suite.
---

# DissolveTiles

Use `com.themikudev.mainfx.sapphire_dissolvetiles` for a tile-shuffle dissolve. Required image input: `--effect-input to=<image>` (source is outgoing, `to` is incoming).

- `progress` 0..1 (Sapphire Dissolve Percent; NOT 0..100); exact 0 returns source, exact 1 returns `to`. `transition_dir` reverses; `auto_trans=true` ramps by layer frame position. `slow_in`/`slow_out` (0.2/0.2) Hermite-ease the ratio.
- Shuffle: `tiles` (10; clamped 1..64), `tile_rel_width`/`tile_rel_height` (1/1), `scramble_speed` (2; 0 disables tiling), `scramble_rel` (vec2 1/1), `scramble_rel_from` (1), `scramble_rel_to` (-1 = opposite re-form direction), `rotate_warp_dir` (degrees), `seed` (0.5).
- `dissolve_delay` 0.6 holds the layers until 60% then cross-fades over the last 40% (0 = smooth throughout, 1 = hold outgoing to the end). `combine`: "From Over To" (default; outgoing tiles reveal incoming behind) or "To Over From" (incoming scrambles in on top).
- `opacity`: Normal (default), All Opaque (alpha 1), As Premult. One nearest sample per clip; outside-image samples are transparent.
- Presets: start, quarter, half_defaults, half_no_delay, half_to_over_from, half_big_tiles, half_vertical, half_rotated, three_quarter, reverse_half, full.
- Limits: single pass, 2 hashes + at most 8 channel lookups per interior pixel, hard tile edges (no motion blur); shared Sapphire framework controls are not exposed. Example: `--effect-plugin com.themikudev.mainfx.sapphire_dissolvetiles --effect-preset half_big_tiles --effect-input to=shot2.png`.
