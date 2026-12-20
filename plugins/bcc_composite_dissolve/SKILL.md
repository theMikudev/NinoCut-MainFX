---
name: mainfx-bcc-composite-dissolve
description: mainfx-bcc-composite-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Composite Dissolve

Use `com.themikudev.mainfx.bcc_composite_dissolve` for a clean-room BCC Composite Dissolve transition that shapes a classic dissolve midpoint with two apply modes, Apply Mix, levels/gamma and ease. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions; intended for opaque clips.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass modes and grade).
- Composite: `mix_from` Normal | Add | Screen | Multiply | Overlay | Soft Light | Hard Light (default Normal); `apply_mode` same options (default Overlay); `apply_mix` 0..100% (default 100; 0 = Mix From only, 100 = Apply Mode only).
- Levels & Gamma (composite midpoint only, neutral defaults): `brightness` -100..100% (default 0), `contrast` 0..400% (default 100), `gamma` 0.1..4 (default 1).
- Animation Tuning: `ease_in` (label Glow Ease In) and `ease_out` (label Glow Ease Out), 0..100% (default 0; quadratic blends on the dissolve/midpoint ramp).

## Presets
`overlay_mid`, `subtle_soft_light`, `screen_glow`, `multiply_dip`, `cross_mode_blend`, `full`.

## Notes
- Single pass, no loops/passes; active path is two nearest RGBA taps (source + `to`), direct blend math and optional levels/gamma. Constant per-pixel fuel. At `u=0.5` the midpoint weight is 1; at both ends it is 0 so output matches pure source/to.
- Clean-room approximations: apply-mode formulas (Soft Light uses Pegtop), midpoint weight `4u(1-u)`, Levels & Gamma exposure and easy-to-use `mix_from` / `apply_mode` / `apply_mix` names are MainFX choices; the research table lists only Glow Ease In/Out and UI-only View Ease Curve. Shared host controls are omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_composite_dissolve --effect-preset overlay_mid --effect-params '{"completion":50}' --effect-input to=shot2.png`.
