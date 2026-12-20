# BCC RGB Displacement Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_rgb_displacement_dissolve` — a clean-room remake of the Boris FX Continuum 2027 **BCC RGB Displacement Dissolve** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/bcc-rgb-displacement-dissolve.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Two-input transition that progressively reveals required image input `to` beneath `source` through a source-derived displacement map, a soft linear/radial region matte and optional animated RGB channel misalignment.

1. **Exact endpoints.** Completion (or Auto progress) at 0/100 returns source/nearest `to` before any map, region, sample or grade work.
2. **Envelope & timed dissolve.** Ease In/Mid/Out shape `env = (4u(1-u))^(1+EaseMid)` using squared ease blends. The dissolve front is `D = clamp(0.5 + (p-0.5)/max(dissolve_duration/100, 0.0001), 0, 1)`.
3. **Region Animation Group.** When Region Animation is on, a reveal matte is computed from region coordinate r: Linear uses the projection along Direction from Center Point, normalized to 0..1 across the frame; Radial uses distance from Center Point over the farthest corner. Animation Type Reverse flips r. The matte is `1 - smoothstep(D-w, D+w, r)` with half-width `w = 0.001 + 0.45*Softness/100`; Softness 0 gives a crisp front. When Region Animation is off the matte is the uniform D.
4. **Displacement Map Group.** The map layer is the outgoing `source` image. Pre Blur applies a bounded 5-tap cross average (center weight 2, four neighbours at radius `pre_blur/100*24` pixels). Map Black/White Levels remap the selected channel to 0..1, Map Gamma applies `pow(m, 1/gamma)`, and Blur Threshold blends the map toward `m^2(3-2m)` to soften midtone transitions. Horiz and Vert Channel each pick Red, Green, Blue, Luma or Alpha.
5. **Displacement Group.** When Render Displacement is on: `dx = MaxHoriz * Master * (mapH - HorizRef) * env * (0.35+0.65*m)`, and likewise `dy` from the vertical channel/reference. Offsets are clamped to 25% of the shorter frame side. Source and `to` are sampled nearest at `(x+dx, y+dy)` and mixed by the reveal matte m.
6. **RGB Misalignment Group.** When enabled, opacity/offset animation factors follow Misalignment Animation: animate opacity only at static offsets, offsets only at static opacity, or Both. Each channel samples the displaced source/to blend at `(x+dx + offset*offsetFactor, y+dy + offset*offsetFactor)`, scales by its Intensity, and mixes with the center channel by animated opacity. Out-of-frame samples are transparent unless Reflect Edges mirrors them with repeating pixels. Apply Mode (Normal/Add/Screen/Multiply/Overlay) and Apply Mix composite the misaligned image over the pre-misalignment image.
7. **Color peaks.** Brightness Peak and Contrast Peak (100 neutral) scale the final image by the midpoint envelope; RGB is clamped to output alpha (premultiplied RGBA8).

### Clean-room approximations and limitations

- Documentation lists 37 controls/notes in 5 groups plus working controls, without defaults, ranges, formulas or presets. Defaults, bounds, map-layer choice (source image), the displacement formula, region matte coupling to D, and channel-offset pixel units are clean-room choices.
- `Animation Type` options (Forward/Reverse) and `Region Type` options (Linear/Radial) are clean-room option sets inferred from the control notes because the official options were not listed.
- Apply Mode offers five representative modes; the HUD-only `View Ease Curve` and Continuum shared host controls are omitted.
- Auto animation uses NinoCut sequence length (duration x fps). Pre Blur uses a 5-tap cross kernel, not a full 2D blur.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
| `render_misalignment` | bool | true | bool | RGB Misalignment Group |
| `misalignment_animation` | enum | Both | Misalignment Opacity, Red/Green/Blue Offset, Both | RGB Misalignment Group |
| `misalignment_opacity` | float | 100 | 0..100 percent | RGB Misalignment Group |
| `red_offset` | vec2 | [12, 0] | pixels | RGB Misalignment Group |
| `green_offset` | vec2 | [0, 0] | pixels | RGB Misalignment Group |
| `blue_offset` | vec2 | [-12, 0] | pixels | RGB Misalignment Group |
| `red_intensity` / `green_intensity` / `blue_intensity` | float | 100 | 0..200 percent | RGB Misalignment Group |
| `reflect_edges` | bool | false | bool | RGB Misalignment Group |
| `apply_mode` | enum | Normal | Normal, Add, Screen, Multiply, Overlay | RGB Misalignment Group |
| `apply_mix` | float | 100 | 0..100 percent | RGB Misalignment Group |
| `pre_blur` | float | 0 | 0..100 percent | Displacement Map Group |
| `blur_threshold` | float | 0 | 0..100 percent | Displacement Map Group |
| `map_black_level` | float | 0 | 0..1 normalized | Displacement Map Group |
| `map_white_level` | float | 1 | 0..1 normalized | Displacement Map Group |
| `map_gamma` | float | 1 | 0.1..4 | Displacement Map Group |
| `render_displacement` | bool | true | bool | Displacement Group |
| `master_displacement` | float | 100 | 0..200 percent | Displacement Group |
| `horiz_channel` | enum | Red | Red, Green, Blue, Luma, Alpha | Displacement Group |
| `max_horiz_displacement` | float | 60 | -500..500 pixels | Displacement Group |
| `horiz_reference_level` | float | 0.5 | 0..1 normalized | Displacement Group |
| `vert_channel` | enum | Green | Red, Green, Blue, Luma, Alpha | Displacement Group |
| `max_vert_displacement` | float | 60 | -500..500 pixels | Displacement Group |
| `vert_reference_level` | float | 0.5 | 0..1 normalized | Displacement Group |
| `region_animation` | bool | true | bool | Region Animation Group |
| `animation_type` | enum | Forward | Forward, Reverse | Region Animation Group |
| `region_type` | enum | Radial | Linear, Radial | Region Animation Group |
| `direction` | float | 0 | -360..360 degrees | Region Animation Group |
| `softness` | float | 35 | 0..100 percent | Region Animation Group |
| `center_point` | vec2 | [0.5, 0.5] | normalized XY | Region Animation Group |
| `brightness_peak` | float | 108 | 0..200 percent | Region Animation Group |
| `contrast_peak` | float | 108 | 0..200 percent | Region Animation Group |
| `ease_in` / `ease_mid` / `ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group |
| `dissolve_duration` | float | 100 | 0..100 percent | The Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied; also used as the displacement map layer.
- Required image input `to` (incoming/reveal clip), role `image`.
- Output `rgba8`, dimensions `same`; nearest sampling (filter 0, clamp wrap; explicit mirrored repeat only when Reflect Edges is on).

## Presets

Eight presets: `start`, `quarter_shift`, `half_radial`, `half_linear`, `channel_split`, `reverse_center`, `plain_dissolve`, `full`.

## Fuel and performance

Single pass, no buffers or passes. Per active pixel: up to 5 map taps (1 when Pre Blur is 0), 20 channel reads for those map taps, 8 nearest reads for the displaced center base, and at most 6 additional nearest reads for the three split channels (only the needed R/G/B channel each) when misalignment is active — bounded by 34 channel reads worst case, 14 typical. Region, displacement and blend math are closed-form with one bounded loop (<= 5). Endpoints skip all work. Deterministic, non-temporal, well inside 200M base + 1024 fuel per source pixel.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rgb_displacement_dissolve' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_rgb_displacement_dissolve' --out 'D:\fx\ninocut-fx-test\wave14\bcc_rgb_displacement_dissolve\plugin.wasm' --no-package --json
```

MIT License.
