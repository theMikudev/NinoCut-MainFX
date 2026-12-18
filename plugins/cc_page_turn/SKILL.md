---
name: mainfx-cc-page-turn
description: mainfx-cc-page-turn usage notes for the NinoCut MainFX suite.
---

# CC Page Turn

Use `com.themikudev.mainfx.cc_page_turn` to peel/curl a layer like a turning page. Supplying `--effect-input back=paperBack.png` shows that image on the back side; without it (or where transparent) `paper_color` is used. Animate `fold_position` (default [1, 0] = unturned) across the layer: in Classic UI (with `fold_direction`, default -60) it is a point on the fold line; in Top Left/Top Right/Bottom Left/Bottom Right Corner modes it is the dragged corner target. `fold_radius` (px) sets curl sharpness, `light_direction` shades the curl, `back_opacity` fades the back, `shadow_opacity` sets the cast shadow, and `render` selects Full, Frontside or Backside for split compositing. Presets: classic_start, classic_quarter, classic_half, corner_peel, top_left_paper, frontside_only, backside_only, paper_sharp. See README for the curl formulas and approximations.
