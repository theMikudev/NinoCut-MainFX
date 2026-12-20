# BCC Colorize Glow Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_colorize_glow_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Colorize Glow Dissolve** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Colorize Glow Dissolve produces a glow from one image channel, maps it through a gradient, and animates the glow's intensity and region over the transition so the bright colorized layer obscures the underlying dissolve between the two clips.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: completion 0 returns source unchanged; completion 100 returns `to` unchanged. Region, glow, gradient and peak controls are bypassed at both endpoints.
3. **Underlying dissolve**: `d = clamp(0.5 + (t - 0.5) / dd, 0, 1)`, where `t = completion/100` and `dd = max(Dissolve Duration/100, 0.0001)`. Duration 100 dissolves linearly across the whole transition; smaller values concentrate the dissolve in the middle. The base is the premultiplied mix `mix(source, to, d)`.
4. **Region coordinate**: for Circle, normalized radial distance from Center Point to the pixel divided by the largest corner distance from Center Point. For Line, the absolute projection onto Direction `(cos a, sin a)` relative to Center Point, normalized by the largest corner projection magnitude. Both are 0 at the center line/point and 1 at the far edge.
5. **Animation Type**: `R = t` for Out and In; `R = 1 - |2t - 1|` for Out & In and In & Out. Out-type modes keep pixels with `pos <= R`; In-type modes keep pixels with `pos >= 1 - R`. None uses the whole frame. Softness/100*0.5 is the smoothstep half-width in normalized region units (hard step at 0).
6. **Glow amount**: Ease In blends `t` toward `t^2`; Ease Out blends toward `1-(1-u)^2`; the hump `4u(1-u)` is raised to `1 + Glow Ease Mid/100`, so the glow is zero at both endpoints and peaks mid-transition.
7. **Glow channel**: the mixed base is sampled at the pixel and four axis neighbors at radius `max(2, min(width,height)*0.025)` pixels (nearest, clamped). Each point is un-premultiplied and reduced to Luma (Rec.709), Red, Green, Blue or Max RGB. Blended weights are center 0.36 and each neighbor 0.16.
8. **Gradient colorize**: the 0..1 glow channel indexes the multi-stop Glow Gradient (host piecewise-linear gradient lookup). Removal of gradient stop alpha is retained and scales the additive glow. Brightness Peak adds `1 + peak/100 * hump` gain; Contrast Peak applies `1 + peak/100 * hump` around 0.5.
9. **Composite**: additive glow `glow_rgb * gradient_alpha * region * hump` is added to the premultiplied base; alpha becomes `clamp(base_a + add, 0, 1)` and RGB is clamped to the resulting alpha.

### Clean-room approximations and omitted controls

- The research notes give control names and purposes but no internal formulas, defaults, ranges, gradient colors or channel selector. The 5-point cross glow, Rec.709 channel options, blue/cyan/warm-white default gradient, additive compositing, peak formulas, ease curves and region geometry are original clean-room choices; numeric defaults are chosen by MainFX.
- The documented controls do not include an explicit gradient or source-channel picker; `glow_channel` and `glow_gradient` are clean-room extensions needed to realize the documented "glow from one channel with a gradient" behavior.
- Documented UI-only control `View Ease Curve` and shared Continuum host framework features (Mocha/Pixel Chooser, Compare Mode, Beat Reactor, GPU rendering selector) are not exposed. Region animation is driven by `completion` rather than hidden clip-length logic.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. Exact 0/1 return source/to untouched. |
| `animation_type` | enum | None | None / Out / In / Out & In / In & Out | Glow region motion. None affects the whole image at once; Out expands from the center point; In moves from the outer edge inward; Out & In rebounds after expanding; In & Out rebounds after moving inward. |
| `region_type` | enum | Circle | Circle / Line | Shape of the animated glow region: Circle (radial from Center Point) or Line (banded projection along Direction). |
| `direction` | float | 0 | -180..180 degrees | Angle of the Line region front in degrees; 0 measures along x, 90 along y. Ignored for Circle. |
| `softness` | float | 35 | 0..100 percent | Edge feathering of the animated region in normalized region units; 0 gives a hard edge, 100 is maximally gradual. |
| `center_point` | vec2 | [0.5,0.5] | normalized XY | Normalized XY center of the Circle or Line region (0..1 across the frame). |
| `glow_channel` | enum | Luma | Luma / Red / Green / Blue / Max RGB | Image channel used as the glow source before gradient colorization: Rec.709 Luma, Red, Green, Blue or the brightest RGB component. |
| `glow_gradient` | gradient | 5-stop blue/cyan/warm ramp | 2..8 color stops | 2..8 stop color gradient applied to the selected channel value (0..1); colors the glow from deep blue through cyan to warm white. |
| `brightness_peak` | float | 60 | 0..200 percent | Maximum glow brightness gain at the strongest point of the transition; 0 leaves glow colors unchanged, 100 doubles them. |
| `contrast_peak` | float | 30 | 0..100 percent | Maximum contrast boost around mid-gray applied to the colorized glow at the strongest point of the transition; 0 is neutral. |
| `glow_ease_in` | float | 0 | 0..100 percent | Slows the start of the glow amount curve by blending toward a quadratic ease-in. |
| `glow_ease_mid` | float | 0 | 0..100 percent | Sharpens the glow amount peak in the middle of the transition by raising the hump curve to 1 + value/100. |
| `glow_ease_out` | float | 0 | 0..100 percent | Slows the end of the glow amount curve by blending toward a quadratic ease-out. |
| `dissolve_duration` | float | 100 | 0..100 percent | Fraction of the transition over which the underlying source-to dissolve runs, centered at the midpoint; 100 spans the whole transition, lower values concentrate it in the middle. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `soft_circle_glow` | Halfway radial Out glow with a 40% soft edge and a broad blue-cyan halo. | `{"completion":50,"animation_type":"Out","region_type":"Circle","softness":40,"glow_ease_mid":25,"brightness_peak":55,"contrast_peak":20}` |
| `line_sweep` | 35% left-to-right Line reveal driven by the Blue channel with a tighter edge. | `{"completion":35,"animation_type":"Out","region_type":"Line","direction":0,"softness":20,"glow_channel":"Blue","brightness_peak":80,"contrast_peak":35,"dissolve_duration":80}` |
| `rebound_halo` | Out & In circular pulse at 65% completion with symmetric eases and a soft Luma halo. | `{"completion":65,"animation_type":"Out & In","region_type":"Circle","softness":30,"glow_channel":"Luma","glow_ease_in":20,"glow_ease_out":20,"brightness_peak":70}` |
| `letterbox_intro` | In & Out horizontal Line rebounder at 25% with a Red-driven warm glow. | `{"completion":25,"animation_type":"In & Out","region_type":"Line","direction":90,"softness":35,"glow_channel":"Red","contrast_peak":50,"dissolve_duration":90}` |
| `electric_blue` | Halfway circular glow using a custom electric blue gradient override. | `{"completion":50,"animation_type":"Out","region_type":"Circle","softness":25,"glow_channel":"Green","brightness_peak":100,"contrast_peak":40,"glow_gradient":[{"position":0,"color":"#020617"},{"position":0.35,"color":"#1d4ed8"},{"position":0.7,"color":"#22d3ee"},{"position":1,"color":"#f0f9ff"}]}` |
| `full` | 100%: output is the to image only. | `{"completion":100,"animation_type":"None","region_type":"Circle"}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Default completion 0 and completion 100 take exact early-outs (source return / four nearest `to` taps) and skip all region/glow math. The active path has no loops or extra passes: 5 base sampling points (center + 4 axis neighbors) for source and `to`, all nearest clamped taps (40 channel reads, equivalent to 10 RGBA taps), one 0..1 gradient lookup and direct arithmetic. Cost is constant per pixel and independent of resolution or parameter values. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
