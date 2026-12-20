# BCC Composite Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_composite_dissolve` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Composite Dissolve** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Composite Dissolve varies an ordinary dissolve by combining apply modes with levels and gamma adjustments to shape the dissolve midpoint. Hard Light, Soft Light and Overlay raise midpoint color intensity to avoid the washed-out look of a plain dissolve; Multiply, Screen and Add create glow-like dissolves or dip-to-black / dip-to-white midpoints. Mix From and Apply Mode select two apply modes, and Apply Mix blends between them.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions. The documented filter targets fully opaque clips.
2. **Early-outs**: completion 0 returns source unchanged; completion 100 returns `to` unchanged. Ease, modes, levels and gamma are bypassed at both endpoints.
3. **Ease**: `t = completion/100`; Ease In blends `t` toward `t^2`; Ease Out then blends toward `1-(1-u)^2`, giving the eased progress `u`. Both clips are un-premultiplied to straight RGB with clamp 0..1.
4. **Classic dissolve**: `linear = mix(source_rgb, to_rgb, u)`.
5. **Apply modes**: mode index order is Normal, Add, Screen, Multiply, Overlay, Soft Light, Hard Light. For straight channel values `a` (source) and `b` (to): Normal = `mix(a,b,u)`; Add = `a+b`; Screen = `1-(1-a)(1-b)`; Multiply = `a*b`; Overlay = `a<0.5 ? 2ab : 1-2(1-a)(1-b)`; Soft Light = Pegtop `(1-2b)a^2 + 2ba`; Hard Light = `b<0.5 ? 2ab : 1-2(1-a)(1-b)`. Mix From and Apply Mode each produce a full RGB result, blended per channel by Apply Mix/100.
6. **Levels & Gamma**: if Brightness, Contrast or Gamma are non-neutral, the combined composite color is transformed as `pow(max((c - 0.5)*contrast/100 + 0.5 + brightness/100, 0), 1/gamma)` and clamped to 0..1. Use Brightness, Contrast and Gamma to lift, crush or shape the midpoint color produced by the apply modes.
7. **Midpoint blend**: weight `w = 4u(1-u)` (zero at both endpoints, one at `u = 0.5`). Output straight RGB is `mix(linear, composite, w)`. Alpha is the classic linear mix `mix(source_a, to_a, u)`; output RGB is multiplied by alpha and clamped.

### Clean-room approximations and omitted controls

- The research notes expose only the Animation Tuning table (Glow Ease In/Out, View Ease Curve) and describe the apply-mode behavior in prose without formulas, defaults or ranges. The mode formulas, Pegtop Soft Light variant, midpoint weight `4u(1-u)`, exposure of Mix From / Apply Mode / Apply Mix, and the Levels & Gamma parameterization (Brightness, Contrast, Gamma) are original clean-room choices; numeric defaults are MainFX selections.
- Documented UI-only control `View Ease Curve` and shared Continuum host framework features (Mocha/Pixel Chooser, Compare Mode, Beat Reactor, GPU rendering selector) are not exposed.
- The filter is modeled for opaque clips; alpha is mixed linearly and composite modes operate on un-premultiplied RGB so semi-transparent edges degrade gracefully rather than matching any host-specific alpha behavior.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the dissolve. Exact 0/1 return source/to untouched. |
| `mix_from` | enum | Normal | Normal / Add / Screen / Multiply / Overlay / Soft Light / Hard Light | First apply mode combined with Apply Mode. Normal uses the classic linear mix; set Mix From to Normal and lower Apply Mix to introduce only part of the main mode. |
| `apply_mode` | enum | Overlay | Normal / Add / Screen / Multiply / Overlay / Soft Light / Hard Light | Main apply mode shaping the midpoint: Add/Screen dip toward white, Multiply dips toward black, Overlay/Soft Light/Hard Light raise midpoint color intensity. |
| `apply_mix` | float | 100 | 0..100 percent | Blends between the Mix From result (0%) and the Apply Mode result (100%) before midpoint weighting. |
| `brightness` | float | 0 | -100..100 percent | Additive brightness offset applied to the composited midpoint color; 0 is neutral. |
| `contrast` | float | 100 | 0..400 percent | Contrast around mid-gray applied to the composited midpoint color; 100 is neutral. |
| `gamma` | float | 1 | 0.1..4 x | Gamma exponent applied to the composited midpoint color; values above 1 brighten it, below 1 darken it. |
| `ease_in` | float | 0 | 0..100 percent | Slows the start of the dissolve/midpoint curve by blending toward a quadratic ease-in. |
| `ease_out` | float | 0 | 0..100 percent | Slows the end of the dissolve/midpoint curve by blending toward a quadratic ease-out. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. Apply modes are designed for fully opaque clips. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `overlay_mid` | Halfway dissolve with Normal as the base and full Overlay shaping at the midpoint. | `{"completion":50,"mix_from":"Normal","apply_mode":"Overlay","apply_mix":100}` |
| `subtle_soft_light` | Halfway dissolve that introduces only 60% Soft Light with a lifted, slightly brighter midpoint. | `{"completion":50,"mix_from":"Normal","apply_mode":"Soft Light","apply_mix":60,"brightness":4,"gamma":1.05}` |
| `screen_glow` | Halfway Screen composite at 75% Apply Mix for a soft glow-like dissolve. | `{"completion":50,"mix_from":"Normal","apply_mode":"Screen","apply_mix":75,"contrast":105}` |
| `multiply_dip` | Halfway Multiply composite with added contrast for a dip-to-black character. | `{"completion":50,"mix_from":"Normal","apply_mode":"Multiply","apply_mix":100,"contrast":125,"gamma":0.9}` |
| `cross_mode_blend` | Halfway blend of Screen (Mix From) and Hard Light (Apply Mode) at 55% Apply Mix. | `{"completion":50,"mix_from":"Screen","apply_mode":"Hard Light","apply_mix":55}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 and 100 take early-outs (source return / four nearest `to` taps). The active path has no loops or extra passes and uses only two nearest sampling points (source RGBA + `to` RGBA, eight channel reads), direct arithmetic, six pure blend-function calls (three channels each for Mix From and Apply Mode) and one levels/gamma pass only when non-neutral. Per-pixel cost is constant and resolution-independent. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
