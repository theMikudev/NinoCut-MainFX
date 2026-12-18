# CC WarpoMatic

NinoCut MainFX effect `com.themikudev.mainfx.cc_warpomatic` (After Effects 27.0.1 Transition -> Cycore -> CC WarpoMatic). Two-input transition: **source** is the outgoing layer, **`to`** (`--effect-input to=<path>`) is the revealed layer. Premultiplied RGBA8 in/out; two internal rgba32f passes compute and blur the reactor field.

## Behavior and formulas

- **Reactor field** (pass `reactor`, per pixel, Rec.709 luma `L = 0.2126*r + 0.7152*g + 0.0722*b` of premultiplied color):
  - **Brightness**: `R = L(source)`.
  - **Brightness Differences**: `R = |L(source) - L(to)|`.
  - **Contrast Differences**: local contrast `C = |L(x+1,y) - L(x-1,y)| + |L(x,y+1) - L(x,y-1)|` (nearest taps) for each layer; `R = clamp(0.5*|C_source - C_to|, 0, 1)`.
  - **Local Differences**: `d(x,y) = |L_source - L_to|` at the pixel and its four nearest neighbors; `R = clamp(0.5*d0 + 0.125*(d_left + d_right + d_up + d_down), 0, 1)`.
- **Smoothness** (pass `reactor_blur`): 3x3 Gaussian [1 2 1; 2 4 2; 1 2 1]/16 sampled at spacing `step = min(48, smoothness/100 * max(min(width,height)*0.06, 1))` pixels from the reactor pass. Smoothness 0 samples the center 9 times (no blur); 100 spreads the blur by ~6% of the shorter frame side (capped at 48 px).
- **Completion**: `c = clamp(completion, 0, 100)/100`, warp envelope `env = sin(pi*c)` (0 at both endpoints). Warp pixel amplitude `amt = clamp(warp_amount, -100, 100)/100 * min(width, height) * 0.25 * env`; negative Warp Amount negates the displacement.
- **Warp field** from the blurred reactor `R0` at `(x, y)`: gradient `(gx, gy) = (R( x+2) - R(x-2), R( y+2) - R(y-2)) / 4` sampled from `reactor_blur`; normalized direction `(nx, ny) = (gx, gy)/hypot(gx, gy)` (zero when the gradient vanishes). Radial unit vector from frame center `(rcx, rcy)/|r|`. Field `fx = nx*clamp(|g|, 0, 1.5) + (rcx/|r|)*R0*0.45` (and `fy` analogously). Displacement `D = (amt*fx, amt*fy)`.
- **Warp Direction** inverse sampling:
  - **Joint**: sample source at `p + D` and `to` at `p + D`.
  - **Opposing**: sample source at `p + D` and `to` at `p - D`.
  - **Twisting**: rotate the sampling position around frame center by `phi = (amt / half_diagonal) * 2.5 * (0.5 + 0.8*R0)`: source sampled at center + R(-phi)*(p-center), `to` at center + R(+phi)*(p-center), so the two layers appear counter-rotated; phi is also zero at the endpoints through `amt`.
- **Blend Span**: `s = clamp(blend_span, 0, 100)/100`. Cross-blend mask `m = smoothstep(0.5 - s/2, 0.5 + s/2, c)`; `s = 0` gives a hard cut at `c = 0.5`; `s = 1` blends over the whole 0..1 transition. Endpoints are exact: `c <= 1e-6` gives source (untouched, D = 0), `c >= 1 - 1e-6` gives `to` (untouched).
- **Output**: `out = clamp(mix(source(p + D_s), to(p + D_t), m), 0, 1)` per premultiplied channel, bilinear clamp sampling.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing layer (also feeds the reactor field). |
| to | image | yes | Revealed layer (`--effect-input to=<path>`); also feeds the reactor field. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Transition progress; 0 shows source, 100 shows the full to image. Animate 0..100. |
| reactor | enum | "Brightness Differences" | Brightness, Contrast Differences, Brightness Differences, Local Differences | Image information that drives the warp: source brightness, local-contrast difference, brightness difference between source and to, or neighborhood local differences. |
| smoothness | float | 20 | 0..100 (percent) | Blurs the reactor field before it drives the warp; higher values remove small details for a smoother stretch. |
| warp_amount | float | 35 | -100..100 (percent) | Distortion strength (max displacement = 25% of the shorter frame side at 100); negative values reverse the warp direction. |
| warp_direction | enum | "Joint" | Joint, Opposing, Twisting | Joint warps both layers in the same direction, Opposing warps them in opposite directions, Twisting rotates them around the frame center in opposite senses. |
| blend_span | float | 50 | 0..100 (percent) | Portion of the transition during which source and to cross-blend, centered on 50% completion. Smaller values keep each layer sharp longer and make the switch more abrupt; 0 = hard cut. |

## Presets
- **joint_half**: 50% joint warp driven by brightness differences with full cross-blend.
- **opposing_quarter**: 35% opposing warp driven by source brightness with a 60% blend span.
- **twisting_half**: 50% twisting warp driven by local differences with a 50% blend span.
- **contrast_snap**: 50% joint warp driven by contrast differences with a short 15% blend span (abrupt switch).
- **negative_warp**: 60% opposing warp with negative Warp Amount reversing the displacement.
- **full**: Transition complete: the to image is shown.

## Notes, defaults and approximations
The CycoreFX HD 1.8.9 manual documents Completion, Layer to Reveal, Reactor (Brightness, Contrast Differences, Brightness Differences, Local Differences), Smoothness, Warp Amount (negative reverses direction), Warp Direction (Joint, Opposing, Twisting) and Blend Span, but no numeric defaults, ranges, units or internal warp computation. NinoCut defaults: Completion 0, Reactor Brightness Differences, Smoothness 20%, Warp Amount 35%, Warp Direction Joint, Blend Span 50%.

Approximations: AE's Layer to Reveal pop-up is the NinoCut `to` image input (selecting the source layer as `to` approximates "warp only" use). The reactor is derived only from the source and `to` images (no separate reactor layer input); the four reactor formulas, the Gaussian spacing, the gradient + radial displacement field, the counter-rotation Twisting mode and the centered Blend Span window are NinoCut's simplified closed-form model. Ranges: Completion 0..100, Smoothness 0..100, Warp Amount -100..100, Blend Span 0..100. Fuel: reactor pass uses at most 6 bilinear channel taps + 24 nearest channel taps per pixel, the blur pass 9 single-channel bilinear taps, and the final shader 4 reactor samples + 8 bilinear channel taps; fixed costs with only the 3x3 blur loop.