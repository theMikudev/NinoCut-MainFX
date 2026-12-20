# Flicker Freak

NinoCut MainFX clean-room effect `com.themikudev.mainfx.danarchy_flicker_freak` (Digital Anarchy Flicker Freak approximation, slug `danarchy_flicker_freak`, type effect).

## Clean-room note

Flicker Freak is a free Digital Anarchy utility that adds horror-style strobe flicker: the image is shown for one frame, then blacked out for Freak Time frames, Random Freak jitters that duration by a percentage, and Increase Freaky / a No Mask option control a luminance mask that excludes the darkest areas. The public product page publishes no manual, defaults, ranges or formulas. Every algorithm, constant, range, default and preset here is an original clean-room choice; no vendor code, presets or assets were used.

## Behavior

- **Deterministic schedule (pass `ff_build`)**: at pixel `(0,0)` the pass fills a 1024-slot buffer `FF_SCHED` once per invocation. Each cycle writes one visible slot (`0.0`) followed by a blackout run of `d` slots (`1.0`). The cycle index `c` and `random_seed` feed `hash2(c*1.6180339 + 0.37, seed*0.917 + 3.17)`; with `R = random_freak/100`, `d = clamp(round(freak_time * (1 + (2*hash - 1)*R)), 1, 120)`. For `freak_time = 2` and `R = 0.5` the rounded duration spans 1..3 frames. `freak_time = 0` leaves every slot visible. The pattern repeats every 1024 frames and is frame-addressable (no persistent state).
- **Readout (shader)**: the shader reads `FF_SCHED[floor(frame) mod 1024]`. Visible slots, or `freak_time < 0.5`, take the neutral early-out and return clamped source RGBA unchanged.
- **Blackout frame**: source alpha `sa` is kept. RGB is premultiplied; straight RGB is recovered only when the mask is active.
  - **No Mask**: `keep = 0`, so RGB becomes black (`0,0,0`) while alpha stays `sa`; the whole image flashes on and off. Transparent pixels remain transparent because RGB is already premultiplied by alpha.
  - **Luminance Mask**: `luma = 0.2126*R + 0.7152*G + 0.0722*B` on straight RGB. With `k = increase_freaky/100`, `threshold = k*0.45`, `width = mix(0.55, 0.12, k)`, `cut = smoothstep(threshold, threshold + width, luma)`, `keep = 1 - cut`. Dark pixels have `cut = 0` and are excluded from the flicker (they stay visible); bright pixels are cut to black; `increase_freaky` both raises the threshold and narrows the transition, increasing mask contrast.
  - Output RGB is the source premultiplied RGB multiplied by `keep`; alpha is `sa`. Bright areas fade to black, protected shadows persist.
- **Boundaries and caps**: internal blackout durations are rounded and clamped to 1..120 frames even though `random_freak` can push the product outside `freak_time`. Only frames `0..1023` are precomputed per call because the schedule is periodic.
- **Energy / fuel**: pass `ff_build` runs a bounded 1024-slot loop only at pixel `(0,0)` (roughly 1..2.1k simple iterations per call, independent of resolution); every other pixel exits the pass immediately. The shader reads one buffer slot and early-outs on visible frames with zero extra taps; blackout frames use the already-loaded source pixel only (no neighbor taps, no loops). Deterministic RGBA8 throughout.
- **Alpha and color**: alpha is preserved; RGB is premultiplied; luma uses Rec.709 weights. The vendor's exact mask formula and alpha policy are unpublished.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `freak_time` | int | `2` | 0..120 frames | Flicker | Base blackout duration after each single visible frame; 0 disables the effect. |
| `random_freak` | float | `50` | 0..100 % | Flicker | Per-cycle random jitter of Freak Time; 50% with Freak Time 2 gives 1..3 frame blackouts. |
| `mask_mode` | enum | `"Luminance Mask"` | Luminance Mask, No Mask | Flicker | Luminance Mask protects dark pixels during blackout; No Mask blackens the entire frame. |
| `increase_freaky` | float | `50` | 0..100 % | Mask | Raises mask contrast and protects more shadow/midtone pixels from blackout. |
| `random_seed` | int | `1` | 0..99999 | Flicker | Seed for the deterministic per-cycle blackout hash. |

## Presets

| Preset | Description |
| --- | --- |
| `classic_horror` | Freak Time 2, Random Freak 50%, Increase Freaky 50%, Luminance Mask, seed 1. |
| `steady_strobe` | Freak Time 1, Random Freak 0%, Increase Freaky 65%: crisp 1-on/1-off strobe with highlight-only cut. |
| `chaos_strobe` | Freak Time 4, Random Freak 100%, Increase Freaky 75%, seed 7: long irregular blackouts. |
| `no_mask_blackout` | Freak Time 2, Random Freak 0%, No Mask: full-frame flashes. |
| `slow_bulb` | Freak Time 6, Random Freak 60%, Increase Freaky 35%, seed 3: dying-bulb cadence. |

## Inputs and output

Implicit `source` only; no extra inputs. Output is `rgba8`, dimensions `same`, premultiplied RGBA. Works on RGBA8 frames of any size; `frame` drives the schedule, so animate/render sequentially or at any frame index deterministically.

## Approximations, caps and fuel

- **Schedule approximation**: the vendor does not document how random durations are drawn or whether they use persistent state. This plugin precomputes a repeating 1024-frame cycle from `hash2` so every frame is deterministic and random-access. Changing `random_seed`, `freak_time` or `random_freak` regenerates the schedule from frame 0; it does not continue an earlier random sequence. Blackouts are clamped to 1..120 frames.
- **Mask approximation**: "excludes darkest areas from flicker" is implemented as `keep = 1 - smoothstep(threshold, threshold+width, luma)` with a Rec.709 luma and linear thresholds controlled by `increase_freaky`. The vendor's mask curve is unpublished. During a blackout the kept shadows stay at full source brightness rather than being dimmed.
- **Alpha**: alpha is preserved, RGB is premultiplied and dimmed toward black; No Mask yields opaque black over the original alpha coverage. The public page does not specify alpha behavior.
- **Fuel**: bounded 1024-slot schedule loop once per call at pixel (0,0), one buffer read per pixel, zero neighbor taps; visible frames early-out, blackout frames use the already-loaded source pixel. No loops in the per-pixel shader.
- **SDK**: built with NinoCut plugin SDK 1.8.0.
