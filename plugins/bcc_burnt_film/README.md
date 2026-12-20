# BCC Burnt Film

NinoCut MainFX effect `com.themikudev.mainfx.bcc_burnt_film` (clean-room remake of Boris FX Continuum 2027 **BCC Burnt Film**, category BCC Transitions). Output is `rgba8`, same dimensions, premultiplied RGBA. **source** is the outgoing film layer; required image input **`to`** is the incoming/revealed image (`--effect-input to=shot2.png`).

## Model

- A deterministic 4-octave `fbm2` field `f` in 0..1 is built in aspect-relative coordinates from `scale_x`/`scale_y` (or `scale_x` for both when Lock to Scale X is on) and shifted by `position`; `seed` selects the pattern. **Shape** replaces or reshapes the field: Organic uses `f` directly, Ripple mixes `f` with radial fronts `0.5+0.5*sin(r*24 + f*2pi)` (60%), and Bands uses wavy parallel fronts `0.5+0.5*sin((u*0.9+v*0.55+f*2.4)*2pi)`. **Ripple** then adds `ripple/100 * 0.16 * sin(r*30 + f*18 + position)` around the frame center (`r` = distance from center / short side), clamped to 0..1.
- Effective progress `c` comes from `completion/100` (Percent Done) or `frame/(duration_frames-1)` (Auto), then Ease In/Out exponents and optional Reverse. `c <= 1e-6` returns source; `c >= 1-1e-6` returns `to`.
- Burn front threshold `th = mix(1.12, -0.12, c)` and signed field `d = f - th`. The hole mask (amount of `to`) is `m = smoothstep(-0.012, 0.012, d)`. Outside the hole (`d < 0`), char coverage is `1 - smoothstep(0, char_w, -d)` and hot burn coverage is `1 - smoothstep(0, burn_w, -d)`, with widths `char_w = max(0.004, 0.11*CharAmount/100)`, `burn_w = max(0.001, 0.032*BurnAmount/100)`. Inside the hole (`d >= 0`), flare coverage is `1 - smoothstep(0, flare_w, d)` with `flare_w = max(0.002, 0.055*FlareAmount/100)`. Larger amounts widen the bands; threshold span 1.24 leaves a short dead zone near 0% and 100% where only the outer part of the bands is visible (exact endpoints early-out).
- Layering in premultiplied RGBA: base = `mix(source, to, m)`; then Char, Burn and Flare are composited with source-over in that order. Each color's alpha scales its band opacity; Flare is further multiplied by 0.82. This produces a dark opaque outside edge, a hot solid ring, and a pale translucent inner edge.
- **Auto** animation uses `frame/(duration*fps - 1)` and clamps out-of-range frames; with a single-frame timeline it yields 0. **Reverse** flips effective progress, so 0% shows `to` and 100% shows source.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition completion 0..100. Used when animation is Percent Done. |
| animation | enum | "Percent Done" | Percent Done, Auto | Percent Done uses completion; Auto ramps completion from frame/(duration_frames-1) across the rendered sequence (0 when duration is one frame). |
| reverse | bool | false | bool | Reverses the progression: regions burned first with Reverse off are burned last, and the effective start/end swap. |
| burn_amount | float | 100 | 0..200 (percent) | Scales the width of the solid hot burn ring at the hole boundary. |
| burn_color | color | #ff7a14 | color | Premultiplied overlaying color of the hot burn ring; its alpha scales ring opacity. |
| flare_amount | float | 100 | 0..200 (percent) | Scales the width of the translucent flare band inside freshly burned holes. |
| flare_color | color | #fff0b0 | color | Color of the translucent inner flare edge (drawn at 82% of its alpha). |
| char_amount | float | 100 | 0..200 (percent) | Scales the width of the opaque charred band outside the burn holes. |
| char_color | color | #2a1208 | color | Color of the charred outside edge that has not burned through; its alpha scales char opacity. |
| position | float | 0 | -10..10 (noise offset) | Translates through the procedural noise field to choose a different burn-hole pattern. |
| lock_scale_x | bool | true | bool | When on, Scale Y follows Scale X to preserve the pattern aspect ratio; when off, Scale Y is independent. |
| scale_x | float | 1 | 0.1..5 (x) | Horizontal scale of the burn noise; larger values stretch the pattern horizontally. |
| scale_y | float | 1 | 0.1..5 (x) | Vertical scale of the burn noise when Lock to Scale X is off. |
| shape | enum | "Organic" | Organic, Ripple, Bands | Burn-hole pattern family: Organic (fBm blobs), Ripple (radial fronts modulated by noise) or Bands (wavy parallel fronts). |
| ripple | float | 0 | 0..100 (percent) | Adds a radial sine perturbation to the burn field, producing rings of burns around the frame center. |
| seed | int | 7 |  | Deterministic seed for the procedural burn noise. |
| ease_in | float | 0 | 0..100 (percent) | Slows the start of the progression: effective = raw^(1 + 2*ease_in/100). |
| ease_out | float | 0 | 0..100 (percent) | Slows the end of the progression: effective = 1 - (1 - effective)^(1 + 2*ease_out/100). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming/revealed image (shot B); source is the outgoing film layer. |

## Presets

| Preset | Description |
| --- | --- |
| start | 0%: source only. |
| quarter_burn | 25% with default organic holes and full edge bands. |
| half_organic | 50% organic burn with slight ripple perturbation. |
| heavy_char | 55% burn with wide dark char and hot orange ring. |
| cool_flare | 60% ripple-shaped burn with an icy blue flare and deep navy char. |
| ripple_burn | 45% radial ripple burn with anisotropic noise scaling. |
| end | 100%: to image only. |

## Documented approximations and limits

- The official Continuum documentation lists Animation (Auto/Percent Done), Reverse Effect, Layer to Reveal, Burn Amount, Burn Color, Flare Color, Char Color, Flare Amount, Char Amount, Position, Lock to Scale X, Scale X, Scale Y, a map Layer Function / Map Layer / Map Level / Blend / Choke set, Random Seed, Shape, Ripple, and Ease In/Ease Out. It does not publish numeric defaults, ranges, the noise function or the exact layering formulas; all defaults, ranges, shapes and formulas above are clean-room choices. A **map layer** input is not exposed in this plugin: only deterministic procedural noise is used (no custom alpha/luma matte map).
- **Layer to Reveal** is not a parameter because NinoCut transitions always reveal the explicit required `to` input. `View Ease Curve`, Mocha/Pixel Chooser masking, Compare Mode, GPU Rendering and host preset UI are not exposed. Auto is a deterministic frame-ratio approximation, not host timeline introspection.
- Ranges are capped: Burn/Flare/Char Amount 0..200%, Position -10..10, Scale X/Y 0.1..5, Ripple 0..100%, Ease In/Out 0..100%, completion 0..100%. Color alpha (#rrggbbaa) acts as band strength. At exact effective 0/1 the shader early-outs and no burn bands are drawn.
- **Fuel:** one direct pass, no auxiliary passes. Interior pixels evaluate one 4-octave `fbm2` call, 4 nearest samples of `to` (source channels are already loaded), and at most one extra `sin`/`hypot` for shape/ripple or two extra `hypot`/`sin` pair when Ripple is active. No blur taps, spatial loops or texture lookups; exact 0/1 frames do zero of this work. Well within the 1.8.0 per-pixel fuel budget at HD.
- License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
