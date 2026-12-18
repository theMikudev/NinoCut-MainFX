# CC Bender

NinoCut MainFX effect `com.themikudev.mainfx.cc_bender` (After Effects 27.0.1 Distort, Cycore CC Bender, catalog `fx-native-cc-bender`).

CC Bender bends the layer sideways between two control points, Base (Point A) and Top (Point B), using one of four shape styles: Bend, Marilyn, Sharp, or Boxer. Amount sets the signed bend displacement and Adjust To Distance switches Amount from absolute pixels to a percentage of the Base-to-Top distance. Output is `rgba8`, same dimensions, premultiplied RGBA sampled bilinearly with clamped edges inside the layer.

## Formula (explicit NinoCut definition)

Normalized handles are converted to pixels: `B = (base.x*(W-1), base.y*(H-1))`, `T = (top.x*(W-1), top.y*(H-1))`. Let `L = |T-B|`, `t = (T-B)/L`, `n = (-t.y, t.x)`. If `L <= 0.0001` the handles coincide and the map is exact identity. For each output pixel `p`:

- **Local coordinates:** `a = (p-B)·t` (distance along the Base-to-Top axis), `c = (p-B)·n` (signed sideways offset).
- **Active span:** `s = clamp(a / L, 0, 1)`. Inside 0..1 the pixel lies between Base and Top; outside, s clamps to 0 (far side of Base) or 1 (beyond Top), so moving the handles closer shrinks the active bend band as documented.
- **Effective displacement:** `D = clamp(Amount, -1000, 1000)` pixels when Adjust To Distance is off; `D = clamp(Amount, -1000, 1000) / 100 * L` when Adjust To Distance is on. Thus Amount is absolute pixels in the first mode and percent of the Base-to-Top distance in the second.
- **Style profile `P(s)`** (all satisfy `P(0)=0`, `P(1)=1`):
  - **Bend:** `P(s) = s^2` — zero slope at Base, bending concentrates toward Top; the Top side shifts fully sideways while Base stays put.
  - **Marilyn:** `P(s) = s + 0.08 sin(2 pi s)` — a smooth monotonic S-wiggle bulging ahead in the lower half and easing in the upper half for a curvaceous bend.
  - **Sharp:** `P(s) = 2.4 s` for `s <= 0.5`, and `P(s) = 1.4 - 0.4 s` for `s > 0.5` — a triangular tent peaking at `P(0.5)=1.2` with a sharp corner at the midpoint, then returning to `P(1)=1.0` at Top.
  - **Boxer:** `P(s) = s^2 (3 - 2s)` (smoothstep) — a smooth full-span S-bend that still forces the Top area sideways, like a boxer ducking and weaving.
- **Forward map:** `F(a,c) = B + t*a + n*(c + D*P(s))`. Axis position `a` and therefore `s` are unchanged, so the inverse is closed form with no iteration: for output `(a,c)`, compute `s`, `c_src = c - D*P(s)`, and source coordinate `q = B + t*a + n*c_src`.

If `q` lies inside `[0, W-1] x [0, H-1]` (0.0005 px tolerance, clamped to the layer before sampling) the source is sampled bilinearly at `q` with premultiplied RGBA; otherwise the pixel is transparent `(0,0,0,0)`. Positive Amount shifts content toward `+n` (for the default bottom-to-top Base/Top handles, `n=(1,0)` shifts toward the right); negative shifts toward `-n`.

## Defaults and limits (NinoCut choices)

Adobe/Cycore documents the five controls and qualitative style behavior but no numeric defaults, Amount units/ranges, internal formulas, or lighting/shading controls. NinoCut defaults: Amount `0`, Style `Bend`, Adjust To Distance off (absolute, matching the manual's stated default), Base `[0.5, 1.0]`, Top `[0.5, 0.0]`. Ranges: Amount `-1000..1000` (pixels or percent depending on Adjust To Distance), normalized vec2 handles. Defaults are exact identity because Amount 0 makes the shift zero. No shading or lighting controls are documented for CC Bender and none are added; the effect only resamples existing premultiplied color/alpha. Limits: one pass, one bilinear tap per pixel, no iteration, no supersampling.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 0 | -1000..1000 (px) | Signed sideways bend displacement. Absolute pixels when Adjust To Distance is off; when on, interpreted as percent of the Base-to-Top distance (D = Amount/100 * L). |
| style | enum | "Bend" | Bend, Marilyn, Sharp, Boxer | Bend shape profile between Base and Top: Bend concentrates bending near Top; Marilyn adds a curvaceous S-wiggle; Sharp peaks in a triangular crease at the midpoint; Boxer is a smooth full-span S-bend. |
| adjust_to_distance | bool | false | bool | Off: Amount is absolute pixels. On: Amount is relative, scaled by the Base-to-Top distance in pixels (D = Amount/100 * /Top-Base/). |
| base | vec2 | [0.5,1] | normalized vec2 (0..1 = layer) | Base control point (Point A) in normalized layer coordinates (0..1). Local axis coordinate s = 0 here; the region on the far side of Base is unbent. |
| top | vec2 | [0.5,0] | normalized vec2 (0..1 = layer) | Top control point (Point B) in normalized layer coordinates (0..1). Local axis coordinate s = 1 here; content beyond Top translates rigidly by the full Amount displacement. |

## Presets

| Preset | Description |
| --- | --- |
| identity | Amount 0: no displacement. |
| bend_right | Style Bend, Amount +24 px: top shifts right with gradual bending concentrated near Top. |
| bend_left | Style Bend, Amount -24 px: top shifts left. |
| marilyn_curve | Style Marilyn, Amount +28 px: curvaceous S-wiggle through the Base-to-Top span. |
| sharp_peak | Style Sharp, Amount +22 px: triangular crease peaking at the midpoint then settling to the Top displacement. |
| boxer_weave | Style Boxer, Amount +26 px: smooth full-span S-bend with Top forced sideways. |
| relative_arch | Style Boxer with Adjust To Distance on: Amount 35 means 35% of the Base-to-Top distance (about 22 px on a 64 px layer), scaled with handle spacing. |
| horizontal_bend | Base at left middle and Top at right middle, Style Bend, Amount +18 px: right side bends downward. |

## Notes and limitations

- **Closed-form only:** because the sideways shift depends only on the axis coordinate `a`, the inverse subtracts the displacement directly; there is no iteration and no multi-solution ambiguity. Rows along the axis are translated by different amounts, producing the bend/shear deformation.
- **Outside the Base..Top span:** the profile is clamped, so content on the Base side is unchanged (`P=0`) and content beyond Top translates rigidly by the full displacement `D` (`P=1`). This is how the NinoCut definition expresses "the affected area decreases when the points move toward each other".
- **Sharp overshoot:** the Sharp tent intentionally overshoots to 1.2x the Amount at the midpoint before settling to 1.0x at Top, producing the sharp triangular crease. It remains single-valued because `a` is unchanged.
- **Clipping:** the frame does not grow; displaced content that samples outside the source rectangle becomes transparent. Alpha is displaced with RGB because sampling is premultiplied. Degenerate Base = Top falls back to identity.
- **Style and Adjust To Distance:** both are static enum/bool selectors (not keyframed by default); Amount and both handles are animatable.
