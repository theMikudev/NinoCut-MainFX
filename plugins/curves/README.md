# Curves

NinoCut MainFX effect `com.themikudev.mainfx.curves` (After Effects 27.0.1 **Curves**, Color Correction).

## Behavior
Curves remaps input brightness to output brightness along user-defined tone curves, offering per-channel control beyond Levels. In After Effects the effect has a Channel selector (RGB, Red, Green, Blue) and a curve graph with a default diagonal identity line; RGB alters all channels with the master curve, while individual channel curves refine one channel each.

For each pixel, straight (unpremultiplied, clamped 0..1) RGB is processed:

1. Master curve on every channel, output clamped to 0..1:
   `m_c = clamp(curve_eval("master_curve", c), 0, 1)` for c in R, G, B.
2. Individual channel curve on the master output:
   `out_r = clamp(curve_eval("red_curve", m_r), 0, 1)`, same for `green_curve` and `blue_curve`.
3. RGB is re-premultiplied by the unchanged alpha.

`curve_eval(name, t)` evaluates the named curve parameter at t in 0..1 using piecewise-linear interpolation between the declared [x, y] points, clamped to the first/last point outside the point range. The master curve is applied before the individual R/G/B curves (Photoshop/AE channel-curve compositing order).

## NinoCut choices and differences from After Effects
- **Curve parameters vs. 256-point editor:** After Effects exposes a 256-point input-to-output curve editor (Bezier or Pencil tool). NinoCut v3 `curve` parameters hold **2 to 16 points** per curve, with non-decreasing x, evaluated piecewise-linearly. This is far fewer points than AE's 256-point map; arbitrary lookup shapes can only be approximated with up to 16 anchors.
- **Channel menu:** In AE the Channel menu is an editor selector (RGB, Red, Green, Blue) that chooses which curve graph you edit; all edited curves remain active. NinoCut exposes the four curves directly as `master_curve`, `red_curve`, `green_curve`, `blue_curve`, all active simultaneously (master first, then per-channel), so no Channel selector parameter is needed.
- **UI-only tools omitted:** Resize buttons, Auto, Bezier/Pencil tool choice, Smooth, Reset and .acv/.amp load/save are After Effects interactive UI features with no documented parameter semantics; they are not plugin parameters.
- Adobe does not document curve defaults beyond the default diagonal line or parameter ranges. NinoCut uses identity [[0,0],[1,1]] for all four curves, requires normalized inputs in 0..1 (outputs clamped to 0..1), and documents the curve format above.
- Curves cannot be animated with keyframes (v3 `curve` parameters reject keyframes); parameters can be switched via presets or `--effect-params` overrides.
- Works on straight clamped RGB; 8-bpc RGBA8 source. Alpha is never modified.

## Parameters
| Name | Type | Default | Format | Description |
| --- | --- | --- | --- | --- |
| master_curve | curve | [[0,0],[1,1]] | 2..16 [x,y] pairs, non-decreasing x | Master curve applied to R, G, B first. |
| red_curve | curve | [[0,0],[1,1]] | 2..16 [x,y] pairs, non-decreasing x | Red-channel curve applied after the master curve. |
| green_curve | curve | [[0,0],[1,1]] | 2..16 [x,y] pairs, non-decreasing x | Green-channel curve applied after the master curve. |
| blue_curve | curve | [[0,0],[1,1]] | 2..16 [x,y] pairs, non-decreasing x | Blue-channel curve applied after the master curve. |

## Presets
| Preset | Description |
| --- | --- |
| `identity` | All curves identity. |
| `s_curve_contrast` | Master S-curve contrast. |
| `film_fade` | Lifted blacks, rolled-off whites. |
| `crush_blacks` | Shadows clipped to black, linear ramp to white. |
| `warm_highlights` | Warm split: red lifted, blue lowered. |
| `teal_orange_split` | Cool teal shadows, warm highlights. |

## Notes and limitations
- Closed-form per pixel (curve evaluation is a bounded branch chain over at most 16 points), no buffers or loops; safe for the 200M WASM fuel budget.
- All four curves are applied on every frame; unused curves stay identity.
- The result is RGBA8 premultiplied; out-of-range curve outputs are clamped to 0..1.
