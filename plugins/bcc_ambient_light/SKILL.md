---
name: mainfx-bcc-ambient-light
description: mainfx-bcc-ambient-light usage notes for the NinoCut MainFX suite.
---

# BCC+ Ambient Light

Use `com.themikudev.mainfx.bcc_ambient_light` for clean-room BCC+ Ambient Light: non-directional diffuse fill that raises overall brightness without shadows or a visible source.

- `brightness` (default 0.35, range -2..4) is additive in straight RGB: 0 = identity, positive lifts, negative darkens. Animate it with ease keyframes for fades or day-for-night ramps.
- `gels` (None, CTB, CTO, Plus Green, Minus Green, Red, Amber, Blue, Magenta, Cyan) tints the light like a lighting gel; `color` (default #ffffff) multiplies it further.
- Presets: `soft_fill` (0.25 neutral), `warm_cto`, `cool_ctb`, `green_screen`, `night_blue`, `blackout` (-0.7 darken).
- Alpha is preserved and RGB stays straight-processed then re-premultiplied, so transparent areas are untouched. No extra inputs. `gpu_rendering` is parity-only.
- Additive model and gel spectra are clean-room approximations of the undocumented BCC+ kernel.
