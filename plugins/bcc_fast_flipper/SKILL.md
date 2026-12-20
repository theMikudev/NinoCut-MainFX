---
name: mainfx-bcc-fast-flipper
description: mainfx-bcc-fast-flipper usage notes for the NinoCut MainFX suite.
---

# BCC Fast Flipper

Effect id `com.themikudev.mainfx.bcc_fast_flipper`. Use for fast, pixel-exact flips and directional mirror reflections.

- `flip`: Horizontally, Vertically, Both, Mirror Left to Right, Mirror Right to Left, Mirror Top to Bottom, Mirror Bottom to Top (static enum).
- `mirror_blend` 0..100% softens the seam on the mirrored side; `mirror_offset` -100..100% moves the mirror line in the mirror direction (positive L->R right, R->L left, T->B down, B->T up).
- `mix_with_original` 0..100% (0 = effect, 100 = original; early-outs at 100% with no matte).
- Optional `matte` input with `use_matte` (white = effect, black = original).
- Presets: `flip_horizontal`, `flip_vertical`, `flip_both`, `mirror_lr`, `mirror_lr_soft`, `mirror_rl_offset`, `mirror_tb_soft`, `mirror_bt_offset`, `half_mix`.
- Animate `mirror_offset` or `mirror_blend` to sweep the mirror line or fade the seam. Sampling is nearest-neighbour, one tap per pixel, no loops; clean-room seam blend and clamping are documented in README.md.
