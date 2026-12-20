# BCC Vignette Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_vignette_wipe` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Vignette Wipe** (BCC Transitions), implemented from the public control descriptions in `research/docs/bcc/bcc-vignette-wipe-1.md` and `research/parts/third_continuum.md`. No third-party source code, binaries or presets were used.

## Behavior

Two-input transition between the implicit `source` clip (outgoing) and the required image input `to` (incoming/reveal clip). Output is premultiplied RGBA8 at source dimensions.

1. **Exact endpoints.** Raw progress <= 0 returns source and raw progress >= 1 returns `to` through early-outs before easing, geometry, borders or color correction. Progress comes from `progress` (0..1) or, with `animation = Auto`, from `frame / (duration_frames - 1)` (0 for a single frame).
2. **Easing.** `ease_in` blends progress with `p^2`, then `ease_out` blends with `1-(1-p)^2`.
3. **Elliptical wipe geometry.** Pixel offsets from `center` are rotated by `rotation`, normalized (by half width/height when `scale_aspect_to_image` is on, else by half the short side), stretched by `aspect` (semi-axes `2^(+/-0.6 x aspect/100)`, higher = wider) and converted to a radial coordinate normalized by the farthest frame corner in the same metric. A linear horizontal bias (right edge leads by default, left edge leads with `invert_wipe`) offsets the reveal threshold so the ellipse sweeps across the frame as it grows: `c = rn x (0.78 + 0.22 x bias)`.
4. **Softness & reveal mask.** `mask = smoothstep(c - w, c + w, p)` with `w = 0.010 + 0.40 x softness/100`. Straight source and `to` colours and alphas are blended by the mask.
5. **Borders Group.** With `borders_enable_all` on, each enabled border (`b1_on`, `b2_on`, `b3_on`) draws a colored band riding the wipe edge in threshold space, shifted by `offset` (negative = toward the revealed interior, positive = outward). Thickness is converted from pixels to threshold units using 85% of the farthest corner distance; `softness` feathers the band inside/outside its edges; `opacity` scales it; `clip_edge` Off keeps the full band, Inside keeps only the revealed half, Outside only the outgoing half. `animate_thickness` scales thickness from 0.25x at the start to 1x at full progress. Borders colorize the composited alpha; they do not create alpha over transparent clips.
6. **Color Correct Group.** Applied to the straight composite after borders: hue rotation around luma (degrees), saturation (`lum + (c-lum)x(1+sat/100)`), temperature (+/-30% red/blue gains), cyan/magenta (+/-25% red/green gains), red/green/blue channel gains, brightness (+0.5 x value/100), contrast (gain `1 + value/100` around 0.5) and gamma (exponent `2^(-value/100)`).
7. **Mix with Original.** Linear blend of the finished straight colour toward the original source, then re-premultiplied by the blended alpha.

### Clean-room approximations and limitations

- Official documentation lists the controls but publishes no defaults, ranges or formulas. All defaults (progress 0, center [0.5,0.5], softness 35, border thicknesses 20/40/60 px, color correct all 0), bounds and the specific threshold-space border/edge mappings are clean-room choices.
- The wipe is an elliptical vignette metric with a horizontal directional bias; borders live in threshold space (approximate pixel thickness via the corner distance) rather than exact Euclidean distance to the ellipse.
- `progress` corresponds to the documented Percent Done slider (0..1 normalized here rather than 0..100). The documented "Layer to Reveal: Incoming/Reveal" popup maps to the required `to` input.
- HUD-only controls (`OSC Enable`, `View Ease Curve`) and shared host controls (Mocha, Pixel Chooser, Compare Mode, GPU Rendering) are omitted or accepted as no-op enum values.
- Auto animation follows the NinoCut sequence length (duration x fps) instead of host transition handles.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| `progress` | float | 0 | 0..1 normalized | Transition |
| `animation` | enum | Percent Done | Percent Done, Auto | Transition |
| `invert_wipe` | bool | false | bool | Transition |
| `center` | vec2 | [0.5, 0.5] | normalized XY | Shape |
| `rotation` | float | 0 | -180..180 degrees | Shape |
| `aspect` | float | 0 | -100..100 percent | Shape |
| `scale_aspect_to_image` | bool | true | bool | Shape |
| `softness` | float | 35 | 0..100 percent | Shape |
| `borders_enable_all` | bool | false | bool | Borders Group |
| `animate_thickness` | bool | false | bool | Borders Group |
| `bN_on` (N=1..3) | bool | false | bool | Border N Group |
| `bN_thickness` | float | 20 / 40 / 60 | 0..300 pixels | Border N Group |
| `bN_softness` | float | 25 | 0..100 percent | Border N Group |
| `bN_offset` | float | 0 | -100..100 percent | Border N Group |
| `bN_opacity` | float | 100 | 0..100 percent | Border N Group |
| `bN_clip_edge` | enum | Off | Off, Inside, Outside | Border N Group |
| `bN_color` | color | #ffffff / #000000 / #ffffff | color | Border N Group |
| `hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue` | float | 0 | -180..180 (hue), -100..100 (others) | Color Correct Group |
| `ease_in`, `ease_out` | float | 0 | 0..100 percent | Animation Tuning Group |
| `mix_with_original` | float | 0 | 0..100 percent | Animation Tuning Group |
| `gpu_rendering` | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Animation Tuning Group |

## Inputs and output

- Implicit `source` (outgoing clip) RGBA8 premultiplied.
- Required image input `to` (incoming/reveal clip), role `image`, `--effect-input to=<image>`.
- Output `rgba8`, dimensions `same` as source; nearest sampling (filter 0, clamp wrap).

## Presets

Twelve presets: `start`, `quarter_vignette`, `half_soft`, `three_quarter`, `full`, `invert_reveal`, `white_border`, `double_border`, `offset_oval`, `square_pixels`, `warm_cinema`, `auto_ease`.

## Fuel and performance

Single pass, no buffers, loops or extra image taps beyond one nearest `source` pixel and one nearest `to` tap. Geometry, mask, three border bands and the color-correct math are closed-form per active pixel; endpoints skip all work and disabled borders are skipped by an outer `borders_enable_all` check. Deterministic and comfortably inside the host fuel budget (200M base + 1024 per source pixel).

## Build

```pwsh
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_vignette_wipe' --check --json
& 'D:\fx\inocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_vignette_wipe' --out 'D:\fx\ninocut-fx-test\wave22\bcc_vignette_wipe\plugin.wasm' --no-package --json
```

MIT License.
