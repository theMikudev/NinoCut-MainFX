---
name: mainfx-bcc_burnt_film
description: mainfx-bcc_burnt_film usage notes for the NinoCut MainFX suite.
---

# BCC Burnt Film

Use `com.themikudev.mainfx.bcc_burnt_film` for a film-burn transition between outgoing `source` and required image input `to` (`--effect-input to=shot2.png`). Output `rgba8`, same dimensions, premultiplied.

- `completion` 0..100% (Percent Done) or `animation="Auto"` (frame/duration ratio). `reverse` flips progression; `ease_in`/`ease_out` 0..100 tune the ramp.
- Burn front: `burn_amount` 0..200 (hot ring width), `burn_color` #ff7a14; `flare_amount` 0..200 (translucent inside width), `flare_color` #fff0b0; `char_amount` 0..200 (opaque outside char width), `char_color` #2a1208. Color alpha scales band strength; Flare is drawn at 82% alpha.
- Pattern: `position` -10..10; `lock_scale_x` true (Scale Y follows Scale X) or false; `scale_x`/`scale_y` 0.1..5; `shape` Organic | Ripple | Bands; `ripple` 0..100; `seed` int 0..9999.
- Exact effective 0% returns source, 100% returns `to`. Single direct pass: one 4-octave `fbm2` per interior pixel + 4 nearest `to` samples; no extra passes or sampling loops.
- Presets: start, quarter_burn, half_organic, heavy_char, cool_flare, ripple_burn, end.
- Approximations: clean-room procedural noise/bands in place of vendor's undocumented burn internals; no map layer/matte input; Auto uses frame/(duration*fps-1); all numeric defaults/ranges are clean-room choices.

