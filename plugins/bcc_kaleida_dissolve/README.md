# BCC Kaleida Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_kaleida_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC Kaleida Dissolve** (BCC Transitions), implemented only from the public control descriptions in `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Clean-room two-input transition that places an animated kaleidoscopic tile prism over an underlying dissolve. Source is the outgoing clip; the required `to` input is the incoming/reveal clip. Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** `completion <= 0` returns the untouched source pixel; `completion >= 100` returns the nearest `to` pixel. The early-outs run before any prism/region math.
2. **Underlying dissolve.** `D = clamp(0.5 + (completion/100 - 0.5) / max(dissolve_duration/100, 0.0001), 0, 1)` mixes unmapped source and `to`.
3. **Animation envelope.** `Ease In` blends the progress curve toward `t^2`, `Ease Out` toward `1-(1-u)^2`, and `Ease Mid` raises the bell hump `(4u(1-u))^(1+EaseMid)`. The prism weight is `W = envelope * region mask`.
4. **Region Animation.** `None` uses the whole frame. `Circle` measures radial distance from `center_point` normalized by the farthest frame corner; `Line` measures absolute distance from a front normal to `direction`, normalized by the farthest corner projection. `Out` grows from the center, `In` starts at the edges, `Out & In` grows then recedes, `In & Out` recedes then grows; `softness` controls smoothstep half-width.
5. **Tile mapping.** Center is `center` when `floating_center` is on, otherwise the layer center. `rotation` rotates the relative pixel offset, `tile_size` sets tile radius in shorter-side units, and styles fold either into mirrored grid/diamond tiles (`Fishead`, `Can Meas`, `Flip Flop`, `Dia Cross`, `Flipper`) or into angular sectors with radial mirror tiles and mild petal modulation (`Unfold`, `Wheel`, `Flower`, `Web`, `Starlish`, `5/6/7/9/10 Point Star`, `Variable Star`). `Variable Star` uses `star_count`; the other angular styles use fixed side counts 6/6/8/12/5/5/6/7/9/10.
6. **Undistort / Flip / Apply.** `undistort` mixes mapped coordinates back toward original pixel coordinates (`100` = original geometry). `flip_source` mirrors mapped sample coordinates around the layer before resampling. `apply_kaleida_to`: `Dissolve` and `Source and Reveal` sample both clips through the mapped coordinates; `Source Layer` maps only source; `Reveal Layer` maps only `to`.
7. **Color Group / Mix.** `brightness_peak` and `contrast_peak` (100 = neutral) are gain/contrast factors interpolated from neutral by `W` and applied to the prism result before it replaces the base dissolve. `mix_with_original` blends the final result toward the plain underlying dissolve.

### Clean-room approximations and limitations

- Boris documents the 16 style names and controls but publishes no formulas, ranges or defaults. The sector counts, grid-folding formulas, petal tilt, bell-hump weight, region normalization and all defaults/ranges are original clean-room choices; this is not a pixel-identical clone of the Continuum tile mapping.
- In a single pass the `Dissolve` and `Source and Reveal` Apply options share the same mapped sampling; only `Source Layer` and `Reveal Layer` differ by leaving one clip unmapped.
- `Mix With Original` blends toward the plain underlying dissolve, not toward the raw outgoing clip.
- `Undistort` above 100 extrapolates past original coordinates (useful for negative/overdrive looks per the documented control).
- HUD-only `View Ease Curve` and Continuum shared host controls (Mocha/Pixel Chooser masking, Compare Mode, GPU Rendering policy, Preserve Alpha) are omitted. Clean-room defaults: `floating_center` on, `tile_size` 0.35, `softness` 25, peaks 110.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `center` | vec2 | [0.5, 0.5] | XY vector | Tile Group | Normalized XY position of the tile center; used when Floating Center is on. |
| `tile_size` | float | 0.35 | 0.05..1.5 x | Tile Group | Kaleidoscope tile size normalized to the shorter frame side; larger tiles contain more of the source. |
| `style` | enum | Wheel | Unfold / Wheel / Fishead / Can Meas / Flip Flop / Flower / Web / Dia Cross / Flipper / Starlish / 5 Point Star / 6 Point Star / 7 Point Star / 9 Point Star / 10 Point Star / Variable Star | Tile Group | Kaleidoscopic tiling/folding pattern. |
| `star_count` | int | 8 | 3..24 | Tile Group | Number of star points used by the Variable Star style and star-like petal modulation. |
| `rotation` | float | 0 | -360..360 degrees | Tile Group | Rotates the kaleidoscope tile pattern around its center. |
| `floating_center` | bool | true | true / false | Tile Group | When enabled the tile center uses Center; when disabled it is fixed to the layer center. |
| `undistort` | float | 0 | 0..200 percent | Tile Group | Removes the kaleidoscope coordinate distortion; 100 returns the plain undistorted source. |
| `mix_with_original` | float | 0 | 0..100 percent | Tile Group | Blends the kaleidoscopic transition back toward the plain underlying dissolve. |
| `flip_source` | enum | None | None / Horizontal / Vertical / Both | Tile Group | Flips the source image before the kaleidoscope tile transform resamples it. |
| `apply_kaleida_to` | enum | Dissolve | Dissolve / Source Layer / Reveal Layer / Source and Reveal | Tile Group | Selects whether the kaleidoscope applies to the mixed transition, only the outgoing source, only the incoming to layer, or both clips. |
| `animation_type` | enum | None | None / Out / In / Out & In / In & Out | Region Animation Group | Direction of the region reveal animation; None applies the kaleidoscope to the whole image at once. |
| `region_type` | enum | Circle | Circle / Line | Region Animation Group | Shape of the animated transition region. |
| `direction` | float | 0 | -360..360 degrees | Region Animation Group | Angle of the linear region front when Region Type is Line. |
| `softness` | float | 25 | 0..100 percent | Region Animation Group | Softness of the region edge. |
| `center_point` | vec2 | [0.5, 0.5] | XY vector | Region Animation Group | Normalized XY center of the region animation. |
| `brightness_peak` | float | 110 | 0..200 percent | Color Group | Maximum brightness boost applied to the kaleidoscopic transition at its peak. |
| `contrast_peak` | float | 110 | 0..200 percent | Color Group | Maximum contrast applied to the kaleidoscopic transition at its peak. |
| `ease_in` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the effect amount starts. |
| `ease_mid` | float | 0 | 0..100 percent | The Animation Tuning Group | Shapes the rate of change in the middle of the transition. |
| `ease_out` | float | 0 | 0..100 percent | The Animation Tuning Group | How slowly the effect amount settles at the end. |
| `dissolve_duration` | float | 100 | 0..100 percent | The Animation Tuning Group | Timing window of the underlying dissolve relative to the transition; lower values concentrate the dissolve around the middle. |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip, shot B), declared in `effect.inputs` with role `image`.
- Output `rgba8`, dimensions `same` as source; premultiplied RGBA with RGB clamped to output alpha. Nearest sampling (`filter 0`, clamp wrap).
- Exact 0/1 handling: `completion <= 0` copies source; `completion >= 100` returns nearest `to`.

## Presets

Six presets (`unfold_center`, `wheel_spin`, `variable_star`, `flip_grid`, `line_reveal`, `full`) cover Unfold, eased circular Wheel, 9-point Variable Star rebound, mirrored Flip Flop, eased Line Flower and the exact 100% endpoint.

| Preset | Description | Overrides |
| --- | --- | --- |
| `unfold_center` | Unfold style with a gentle brightness lift at midpoint. | `completion`=50, `style`=Unfold, `tile_size`=0.35, `rotation`=0, `animation_type`=None, `brightness_peak`=115, `contrast_peak`=112 |
| `wheel_spin` | An outward-growing circular Wheel reveal with eased settle. | `completion`=50, `style`=Wheel, `tile_size`=0.28, `rotation`=35, `animation_type`=Out, `region_type`=Circle, `softness`=30, `ease_out`=40, `dissolve_duration`=80, `brightness_peak`=125, `contrast_peak`=120 |
| `variable_star` | Nine-point Variable Star with an Out & In rebound. | `completion`=45, `style`=Variable Star, `star_count`=9, `tile_size`=0.32, `rotation`=-15, `animation_type`=Out & In, `softness`=35, `ease_in`=20, `ease_out`=30, `ease_mid`=25, `dissolve_duration`=90, `brightness_peak`=130, `contrast_peak`=125 |
| `flip_grid` | Mirrored Flip Flop grid applied to both layers with horizontal source flip. | `completion`=55, `style`=Flip Flop, `tile_size`=0.4, `rotation`=12, `animation_type`=None, `apply_kaleida_to`=Source and Reveal, `flip_source`=Horizontal, `brightness_peak`=108, `contrast_peak`=115 |
| `line_reveal` | Flower tiles revealed by an eased vertical Line front. | `completion`=50, `style`=Flower, `tile_size`=0.3, `rotation`=20, `animation_type`=Out, `region_type`=Line, `direction`=90, `softness`=20, `ease_in`=15, `ease_out`=35, `dissolve_duration`=65, `brightness_peak`=120, `contrast_peak`=110 |
| `full` | Fully on the incoming to image. | `completion`=100 |

## Fuel and performance

Single pass, no render buffers and no loops. Each active pixel performs a constant amount of trigonometry/coordinates plus nearest samples of source and `to` (at most 3 mapped/unmapped positions x 4 channels). Endpoints return after the 0/1 check. The prism/region math is skipped entirely when only endpoints are requested, and there are no taps, FBM calls or dynamic loops.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_kaleida_dissolve' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_kaleida_dissolve' --out 'D:\fx\ninocut-fx-test\wave9\bcc_kaleida_dissolve\plugin.wasm' --no-package --json
```

MIT License.
