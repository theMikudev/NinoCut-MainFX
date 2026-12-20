---
name: mainfx-bcc-vignette-wipe
description: mainfx-bcc-vignette-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Vignette Wipe

Clean-room BCC+ Vignette Wipe (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_vignette_wipe`. Implicit `source` is the outgoing clip; required `--effect-input to=<image>` is the incoming/reveal clip. Output `rgba8` at source dimensions. Exact `progress` 0 returns source, 1 returns `to` via early-outs.

## Parameters
- **Transition:** `progress` 0..1 (default 0); `animation` Percent Done|Auto (Auto uses frame/(duration*fps-1)); `invert_wipe` bool (default false = right-to-left reveal, true = left-to-right).
- **Shape:** `center` [0.5,0.5]; `rotation` -180..180 deg; `aspect` -100..100 (higher = wider); `scale_aspect_to_image` bool (default true); `softness` 0..100 (default 35).
- **Borders Group:** `borders_enable_all` bool (master); `animate_thickness` bool (0.25x -> 1x with progress). Border 1/2/3 Group: `bN_on`, `bN_thickness` (defaults 20/40/60 px, 0..300), `bN_softness` 25, `bN_offset` 0 (-100..100, negative = inward), `bN_opacity` 100, `bN_clip_edge` Off|Inside|Outside, `bN_color` (#ffffff/#000000/#ffffff).
- **Color Correct Group:** `hue` -180..180 deg; `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue` each -100..100 (all default 0).
- **Animation Tuning Group:** `ease_in`, `ease_out` 0..100; `mix_with_original` 0..100 (default 0; 100 = original source); `gpu_rendering` no-op.

## Presets
`start`, `quarter_vignette`, `half_soft`, `three_quarter`, `full`, `invert_reveal`, `white_border`, `double_border`, `offset_oval`, `square_pixels`, `warm_cinema`, `auto_ease`.

## Clean-room notes
- Official docs list controls only; defaults, ranges and formulas are clean-room approximations. The wipe uses an elliptical metric normalized by the farthest corner with a horizontal directional bias; border bands ride the wipe edge in threshold space (thickness converted from pixels via corner distance), so thickness is approximate on strongly non-uniform aspect.
- Borders need both `borders_enable_all` and the individual `bN_on`; they colorize the existing alpha and do not add opacity to transparent clips.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_vignette_wipe --effect-preset white_border --effect-params '{"progress":{"keyframes":[{"frame":0,"value":0},{"frame":30,"value":1}],"interpolation":"ease"}}' --effect-input to=shot2.png`.

## Fuel notes
Single pass, no buffers/loops. At most one nearest `to` tap; border bands and color-correct stages are closed-form (color-correct pow only when gamma != 0). Endpoints skip all work; disabled border groups are skipped. Inside the host fuel budget (200M base + 1024 per source pixel).

See README.md for parameter table, approximations and build commands.
