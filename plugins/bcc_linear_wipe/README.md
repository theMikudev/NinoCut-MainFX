# BCC Linear Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_linear_wipe` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Linear Wipe** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Linear Wipe is documented as an auto-animating straight-line wipe between two clips. The wipe angle accepts any rotation, the edge can be sharp or feathered, and controls cover solid borders, transition color correction and ease tuning.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (initial premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Completion and ease**: `completion` 0..100 becomes `craw`. Ease In blends `craw` toward `craw^2`; Ease Out then blends toward `1-(1-c)^2`. The result is `c`. Exact 0 returns the source untouched and exact 100 returns `to` untouched (all other controls, including border and grade, are bypassed at both ends).
3. **Wipe coordinate**: for angle `a`, direction is `(cos a, sin a)`. The projection of pixel `(x,y)` is normalized to `t` in 0..1 over the frame's projected bounding range; 0 degrees wipes left to right. Pixels with `t <= c` reveal `to`.
4. **Feather**: half-width in normalized space is `0.5 * feather / span_px`. With `feather > 0`, `m = 1 - smoothstep(c - half, c + half, t)`; with 0 it is a hard step.
5. **Border**: active only when Enable All is on, thickness > 0 and opacity > 0, and only during the transition. Signed edge distance is `e = (t - c) * span_px` (positive on the outgoing/source side). The band is centered at `e = border_offset`; Clip Edge Inside adds `+thickness/2` and Outside subtracts `thickness/2`. Distance from the band center is compared with the half thickness, softened by Border Softness symmetrically (minimum 0.5 px anti-alias width). The border color is composited source-over in premultiplied space.
6. **Color Correct**: applied to the active transition output (including any border) after mixing. RGB is un-premultiplied, then: channel gains + Temperature (+20% red / -20% blue at +/-100) + Cyan/Magenta (+/-10% red/blue vs green); Rec.709 saturation; hue rotation; brightness offset; contrast around 0.5; gamma `pow(x, 1/gamma)`; clamp; re-premultiply. Defaults are neutral and skip the grade entirely.
7. **Mix**: premultiplied RGBA is mixed channel-wise with `to` using `m`.

### Clean-room approximations and omitted controls

- The research notes list the border, color and animation control groups but not internal formulas or numerical defaults. Angle/Completion/Feather, border offsets/softness, color matrix constants and ease curves are clean-room parameterizations; defaults for undocumented numeric controls are chosen by MainFX.
- Documented UI-only controls `View Ease Curve`, `OSC Enable` and `GPU Rendering`, plus shared Continuum host framework features (Mocha/PixelChooser, Compare Mode, Beat Reactor) are not exposed.
- Color grade is modeled as a post-mix transition grade; the documentation calls it "overall" and does not define the exact internal stage.
- Border Softness is a symmetric band feather in pixels. At exact completion 0/100 the effect early-outs and no border/grade is applied.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the wipe. |
| `wipe_angle` | float | 0 | -360..360 degrees | Direction of the linear wipe front in degrees; 0 wipes left to right, 90 top to bottom. |
| `feather` | float | 0 | 0..1000 pixels | Softness of the wipe edge measured in pixels; 0 gives a hard edge. |
| `enable_all` | bool | false | true / false | Turns on the solid border between the outgoing and incoming clips during the transition. |
| `border_thickness` | float | 20 | 0..500 pixels | Width of the solid border in pixels. |
| `border_softness` | float | 0 | 0..100 pixels | Softens the inside and outside edges of the border in pixels. |
| `border_offset` | float | 0 | -500..500 pixels | Moves the border perpendicular to the wipe edge; positive shifts toward the still-visible source side. |
| `border_opacity` | float | 100 | 0..100 percent | Opacity of the border in percent. |
| `clip_edge` | enum | "Off" | Off / Inside / Outside | Places the border directly on the wipe edge (Off), inside the outgoing source clip (Inside), or outside it on the revealed side (Outside). |
| `border_color` | color | "#000000" | color | Solid color of the border. |
| `hue` | float | 0 | -180..180 degrees | Rotates hue during the active transition in degrees; 0 leaves colors unchanged. |
| `saturation` | float | 100 | 0..400 percent | Saturation of the transition output in percent; 100 is neutral. |
| `brightness` | float | 0 | -100..100 percent | Additive brightness offset in percent of full scale; 0 is neutral. |
| `contrast` | float | 100 | 0..400 percent | Contrast around mid-gray in percent; 100 is neutral. |
| `gamma` | float | 1 | 0.1..4 x | Gamma exponent; values above 1 brighten midtones, values below 1 darken them. |
| `temperature` | float | 0 | -100..100 percent | White-balance shift: negative cools (blue), positive warms (red). |
| `cyan_magenta` | float | 0 | -100..100 percent | Color balance shift: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..400 percent | Red channel gain in percent; 100 is neutral. |
| `green` | float | 100 | 0..400 percent | Green channel gain in percent; 100 is neutral. |
| `blue` | float | 100 | 0..400 percent | Blue channel gain in percent; 100 is neutral. |
| `ease_in` | float | 0 | 0..100 percent | Slows the start of the completion ramp by blending toward a quadratic ease-in. |
| `ease_out` | float | 0 | 0..100 percent | Slows the end of the completion ramp by blending toward a quadratic ease-out. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `quarter_left` | 25% hard-ish left-to-right reveal with a soft 32 px edge. | completion=25, wipe_angle=0, feather=32 |
| `half_feathered` | Halfway diagonal wipe with 120 px feather and symmetric ease. | completion=50, wipe_angle=45, feather=120, ease_in=30, ease_out=30 |
| `inside_border` | Halfway vertical wipe with a soft gold border held inside the source edge. | completion=50, wipe_angle=0, feather=16, enable_all=true, border_thickness=36, border_softness=4, clip_edge="Inside", border_color="#ffcc33" |
| `outside_border` | 60% upward wipe with a translucent white border offset onto the revealed side. | completion=60, wipe_angle=-90, feather=8, enable_all=true, border_thickness=24, border_softness=10, border_offset=12, border_opacity=80, clip_edge="Outside", border_color="#ffffff" |
| `warm_grade` | Halfway wipe with warmed, saturated, higher-contrast transition colors. | completion=50, wipe_angle=20, feather=60, hue=-15, saturation=125, temperature=45, brightness=4, contrast=115, gamma=1.05 |
| `full` | 100%: output is the to image only. | completion=100, wipe_angle=0, feather=0 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Default parameters take the completion-0 early-out (no `to` fetch, no grade, no loops). During the active transition the default path does four nearest `to` taps, direct arithmetic and no loops or extra passes; border adds no sampling; color correction adds direct math only and is skipped while all grade controls are neutral. Fuel use is constant per pixel and independent of resolution.

License MIT. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.
