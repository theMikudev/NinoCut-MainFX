---
name: mainfx-bcc-multi-stripe-wipe
description: mainfx-bcc-multi-stripe-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Multi-Stripe Wipe

Use `com.themikudev.mainfx.bcc_multi_stripe_wipe` for a clean-room BCC Multi-Stripe Wipe transition. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `progress` 0..1 (default 0; exact 0 = source, 1 = `to`); `orientation` Horizontal (default) or Vertical; `stripes` 2..100 (default 12); `stripe_width` 1..100% (default 100); `softness` 0..100% (default 15); `ease_in`/`ease_out` 0..100.
- Randomize Group: `randomize` Off/Width/Position/Coherent Position/Position and Width/Coherent Pos and Width (default Off); `randomize_amount`, `position_amount`, `width_amount` 0..100% (default 50); `seed` 0..10000; `morph_rate` 0..10.
- Gradient Group: `gradient_on` (default false), `gradient_amount` 0..100%, `gradient_angle` -360..360 deg.

## Presets
`tidy_blinds`, `vertical_random_width`, `drifting_positions`, `coherent_curtain`, `gradient_morph`, `fine_eased`, `full`.

## Notes
- Single pass, no loops; default active path uses 4 nearest `to` taps. Exact progress 0/1 bypass gradient, ease, randomization and softness.
- Clean-room approximations: blind growth, coherent-noise position, width completion curve, gradient bias and ease curve are documented in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_multi_stripe_wipe --effect-preset coherent_curtain --effect-params '{"progress":0.5}' --effect-input to=shot2.png`.
