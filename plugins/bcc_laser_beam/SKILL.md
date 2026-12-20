---
name: mainfx-bcc-laser-beam
description: mainfx-bcc-laser-beam usage notes for the NinoCut MainFX suite.
---

# BCC Laser Beam

Use `com.themikudev.mainfx.bcc_laser_beam` for clean-room BCC Laser Beam: procedural strobing laser swords, parallel beam arrays and foggy volumetric beams composited over footage or output alone.

## Rig and look

- Built-In Light: `position_xy` ([0.12, 0.76]) to `target_xy` ([0.88, 0.26]) in normalized image coordinates; `position_z` / `target_z` (-800..4000) add perspective depth about the image centre. Animate the points for sweeping beams.
- Shape: `start_width` / `end_width` (0.5..200 px, default 12 / 5), `outside_glow_amount` (0..300%, default 80), `length` (10..200%, 100 ends at Target, <100 stops short, >100 extends past it), `fog` (0..100%, default 35).
- Array helper: `beam_count` 1..5 and `beam_spread` 0..400 px for parallel light-sword arrays (Spread is ignored at count 1).
- Color and energy: `light_color` (#ff2947), `intensity` 0..500% (default 100); the beam centre is lifted toward white automatically. `lights_source_on` toggles the rig.
- Strobe: `strobe_on` toggles deterministic time-based flicker; `strobe_amount` 0..100% (100 can turn fully off), `strobe_speed` 0.05..20 Hz, `strobe_random` 0..100% (sine to seeded noise), `strobe_seed` 0..1000.

## Composite and optional input

- `composite_on_source=true` (default): adds beams to the source straight RGB, then applies `apply_mode` (Normal, Multiply, Screen, Overlay, Add, Soft Light) with `apply_mix` 0..100%; source alpha is preserved. `use_source_alpha` gates emission by source alpha.
- `composite_on_source=false`: outputs only the premultiplied beam layer (alpha = strongest emitted channel) for compositing elsewhere.
- Optional `--effect-input fog_map=<image>`: with `use_fog_map=true`, straight luma x alpha scales the procedural fog by `fog_map_amount` 0..100%; identity when omitted.
- `camera` is parity-only; Comp Light Group / host light selection / target-layer controls are not implemented.

## Presets

`red_sword`, `beam_array`, `green_lightsaber`, `strobe_club`, `white_core_blade`, `fog_map_cut`, `layer_only`.

## Fuel notes

Single shader pass; zero taps for beams, one `noise2` per beam only when Fog > 0, four bilinear `fog_map` samples only when Use Fog Map is on and the input exists. Loop bounded 1..5 and skipped when emission gain is zero. Geometry, noise, strobe and color formulas are clean-room approximations, not pixel-identical to Continuum.
