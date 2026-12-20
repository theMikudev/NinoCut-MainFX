---
name: mainfx-bcc-defringe
description: mainfx-bcc-defringe usage notes for the NinoCut MainFX suite.
---

# BCC+ DeFringe

Use `com.themikudev.mainfx.bcc_defringe` to remove purple/blue colour fringing around overexposed highlights, or to inspect per-hue fringe mattes. It is a clean-room BCC+ DeFringe (BCC Lens) effect: one centre classification plus four orthogonal luma probes at `sample_radius`, evaluated only on candidate pixels.

## Key parameters
- `view` (default "Output"): Output applies correction; Red, Green, Blue, Cyan, Magenta, Yellow output the detected hue-excess matte as grayscale with alpha 1.
- `strength` 0..100% (default 60): removal amount in Output; 0 passes the source through untouched.
- `hue_tolerance` 0..100% (default 50): hue-excess divisor `mix(0.30, 0.04, tol)`; higher detects fainter casts.
- `highlight_threshold` 0..100% (default 70): neighbor luma threshold `hl`; soft ramp `smoothstep(hl-0.15, hl+0.15, nmax)`.
- `sample_radius` 1..8 px (default 1): distance of the four orthogonal highlight probes.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`purple_fringe_cleanup`, `strong_sensor_fringing`, `subtle_defringe`, `highlight_safe`, `wide_radius_halo`, `matte_magenta_check`, `matte_blue_check`.

## Notes
- Output removes fringe by blending detected purple/blue pixels toward Rec.709 luma and re-premultiplying by alpha. `ex = max(min(r,b)-g, 0) + 0.5*max(b-max(r,g), 0)`.
- Clean-room approximation: only View is documented by Boris FX; the other controls, ranges and algorithm are clean-room heuristics, and genuinely purple objects near highlights can be desaturated (use Highlight Threshold/Strength to limit). Neighbor luma uses premultiplied source samples.
- No loops/passes/extra inputs. Non-candidate pixels do zero probe taps. Output is source-sized RGBA8.
