---
name: mainfx-universe-unmult
description: mainfx-universe-unmult usage notes for the NinoCut MainFX suite.
---

# Unmult

Clean-room remake of Universe Unmult (`com.themikudev.mainfx.universe_unmult`, catalog `fx-rg-universe-unmult`): turns a black (or, with Invert, white) background into alpha for footage like fire, smoke, water and light elements.

## Controls and defaults

- `enabled`: Unmult checkbox, default on. Off copies the source unchanged.
- `invert`: default off. Off keys black to transparent; on keys white to transparent (same as the Unmult White preset).
- `tolerance`: 0..100%, default 0. Gains the derived alpha key (`1 + tolerance/100`) so near-black/near-white edge pixels are included more. Examples: 0, 25, 30.

## Presets

- `unmult_black` - black background, Tolerance 0.
- `unmult_white` - white background with Invert, Tolerance 0.
- `soft_edges_black` - black background, Tolerance 30.
- `soft_edges_white` - white background with Invert, Tolerance 25.
- `strong_edges` - black background, Tolerance 60.
- `bypass` - Unmult off.

## Tips

- Apply to elements rendered or shot on a solid black or white background, then composite the result over a new background.
- At Tolerance 0 premultiplied RGB is unchanged while alpha is created; raising Tolerance lifts near-background pixels and brightens their premultiplied contribution.
- Source alpha is multiplied by the derived key; transparent pixels remain transparent.
- Fuel: one direct per-pixel pass, no loops or extra samples.
