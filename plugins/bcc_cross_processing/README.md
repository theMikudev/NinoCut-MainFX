# BCC+ Cross Processing

NinoCut MainFX effect `com.themikudev.mainfx.bcc_cross_processing` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Cross Processing** (category BCC Film Style). Built only from public control descriptions and research notes in this repository; no Boris FX code, binaries, LUTs or presets were used.

## Behavior

Cross processing develops one film type in the chemistry intended for another, producing skewed color, boosted saturation and higher contrast. The effect is a closed-form per-pixel color transform:

1. **Unpremultiply** premultiplied RGBA to straight RGB (alpha 0 yields zero RGB).
2. **Channel S-curves** (`curve_graph`, 0..100): `S_k(v) = clamp((mix(v, smoothstep(0,1,v), k) - 0.5) * (1 + 0.45 * max(k - 0.45, 0)) + 0.5, 0, 1)`. Red uses `k = 0.95*curve`, Green `1.05*curve`, Blue `0.80*curve`. The FX Editor-only Curve Graph is approximated by this built-in control.
3. **Process** (enum, default `Slide in Print (E6 to C41)`):
   - **Slide in Print (E6 to C41)** — yellow-green highlights with lifted cyan-blue shadows: `R = R_s^0.98 + 0.03 R_s^2`, `G = G_s^0.90 + 0.04 G_s^2`, `B = mix(0.95 B_s^1.28, B_s^0.78, clamp(1 - 1.15 B_s, 0, 1))`.
   - **Print in Slide (C41 to E6)** — magenta-pink highs and violet-blue shadows: `R = R_s^0.86 + 0.06 R_s(1 - R_s)`, `G = 0.97 G_s^1.06 + 0.02 G_s(1 - G_s)`, `B = mix(0.93 B_s^1.25, B_s^0.82, 1 - B_s) * (0.94 + 0.06(1 - R_s))`.
4. **RGB / Red / Green / Blue** trims: channel offsets = `(rgb + channel)/100`, applied as exposure-style gains `v * 2^(0.8 * offset)` (0 is neutral; RGB is the master offset).
5. **Amount** blends source to processed by Amount/100. **Mix with Original** then blends that result back to the source by Mix/100.
6. **Premultiply** by alpha, clamp to 0..1, quantize to RGBA8.

Neutral early-outs: `amount = 0` or `mix_with_original = 100` pass the source through untouched. `gpu_rendering` is a parity-only no-op (all options produce the same deterministic RGBA8 output). Mocha/Pixel Chooser masks, Compare Mode, Beat Reactor and the FX Editor curve UI are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| amount | float | 100 | 0..100 % | Effect controls | Strength; 0 = neutral early-out. |
| process | enum | Slide in Print (E6 to C41) | Slide in Print (E6 to C41), Print in Slide (C41 to E6) | Effect controls | Cross-processing direction / dye-transfer palette. |
| curve_graph | float | 55 | 0..100 % | Effect controls | Strength of built-in channel S-curves approximating the FX Editor Curve Graph. |
| rgb | float | 0 | -100..100 % | Effect controls | Master RGB balance (exposure-style gain). |
| red | float | 0 | -100..100 % | Effect controls | Red channel balance. |
| green | float | 0 | -100..100 % | Effect controls | Green channel balance. |
| blue | float | 0 | -100..100 % | Effect controls | Blue channel balance. |
| mix_with_original | float | 0 | 0..100 % | Effect controls | 0 = full effect, 100 = original source. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls | Parity-only no-op in NinoCut WASM. |

## Presets

| Preset | Description |
| --- | --- |
| e6_in_c41_classic | Canonical slide-in-print look: yellow-green highs, cyan-blue lifted shadows. |
| print_in_slide | Magenta-pink highs and violet-blue shadows with a strong S-curve. |
| cyan_shadows | Cool editorial variant with blue up and red down. |
| sunkissed | Warm, sun-bleached variant with red up and blue down. |
| faded_editorial | Gentler, brighter print look mixed 20% back toward the source. |
| punchy_fashion | High-contrast magenta-pop cross process. |

## Fidelity notes

The official documentation lists 8 controls (Amount, Curve Graph, RGB, Red, Green, Blue, Mix with Original, GPU Rendering) and states that no numeric defaults, ranges or formulas are published; because different film stocks give different results the filter uses a representative look. All defaults, ranges and formulas above are clean-room approximations. The Curve Graph is exposed as an animatable strength control; the `process` direction selector is an added clean-room control to represent both documented chemical directions.

## Output and performance

Single pass, no extra inputs, source-sized `rgba8`, premultiplied alpha preserved, deterministic per frame. Only arithmetic and `pow`/`smoothstep`/`exp2` are used. Neutral early-outs skip all grading work.
