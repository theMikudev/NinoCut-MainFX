# Strobe Light

NinoCut MainFX effect `com.themikudev.mainfx.strobe_light` (After Effects 27.0.1 Stylize, catalog `fx-native-strobe-light`). Performs an arithmetic operation on the layer color or makes the layer transparent at periodic or random intervals.

## Behavior and exact strobe schedule

- Time comes from the NinoCut host built-ins `time` (seconds) and `frame` (`time = frame / fps`).
- **Strobe window**: `mod(time, Strobe Period) < Strobe Duration`. Each window is the half-open interval `[k*Period, k*Period + Duration)` for integer `k >= 0`. If Duration >= Period the window is always on; if Duration = 0 it is never on.
- **Random Strobe Probability** `p` (0..1): per-frame deterministic roll `u = hash3(frame + 0.5, Random Seed * 0.731 + 2.17, 5.31)` in [0,1). The strobe applies on that frame when `u < p` (p = 0 never, p = 1 always).
- **Active** = window AND roll. When inactive the source is returned unchanged.
- **Strobe = Makes Layer Transparent**: the strobe result is completely transparent (0, 0, 0, 0).
- **Strobe = Operates On Color Only**: alpha is preserved; straight source RGB `s` and Strobe Color `c` are combined per channel by **Strobe Operator**:
  - Copy `c`; Add `s+c`; Subtract `s-c`; Multiply `s*c`; Screen `1-(1-s)(1-c)`; Lighten `max(s,c)`; Darken `min(s,c)`; Difference `|s-c|`;
  - Overlay: `s<0.5 ? 2*s*c : 1-2*(1-s)*(1-c)`; Hard Light: `c<0.5 ? 2*s*c : 1-2*(1-s)*(1-c)`;
  - Soft Light (Pegtop): `(1-2c)*s*s + 2c*s`; Color Dodge: `c>=1 ? 1 : clamp(s/(1-c),0,1)`; Color Burn: `c<=0 ? 0 : clamp(1-(1-s)/c,0,1)` (guard 0.0001); Exclusion `s+c-2*s*c`. Results are clamped to 0..1.
- **Blend With Original** `b = percent / 100`: final premultiplied output = `mix(strobeResult, original, b)` (the original is composited on top). 100% leaves the image unchanged; 0% lets no original show through. In Makes Layer Transparent mode, intermediate values scale the original's alpha by `b`.

Example at 30 fps with Duration 0.1 s and Period 1.0 s: frames 0, 1, 2 (t = 0, 0.033, 0.067 s) are strobed; frame 3 (t = 0.1 s) is not; the pattern repeats every 30 frames.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| strobe_color | color | "#ffffff" | color | Color of the strobe light used by all Operates On Color Only operators. |
| blend_with_original | float | 0 | 0..100 (percent) | Blends the strobe result with the original image composited on top: 100% = no visible effect, 0% = original does not show through. |
| strobe_duration | float | 0.1 | 0..60 (seconds) | How long each strobe stays active at the start of every Strobe Period. |
| strobe_period | float | 1 | 0.01..60 (seconds) | Time between the starts of subsequent strobes. |
| random_strobe_probability | float | 1 | 0..1 | Probability 0..1 that an active strobe window actually applies on a given frame (deterministic hash of frame and Random Seed). |
| strobe | enum | "Operates On Color Only" | Makes Layer Transparent, Operates On Color Only | Makes Layer Transparent turns the layer transparent during a strobe; Operates On Color Only applies Strobe Operator to color and keeps alpha. |
| strobe_operator | enum | "Add" | Copy, Add, Subtract, Multiply, Screen, Lighten, Darken, Difference, Overlay, Hard Light, Soft Light, Color Dodge, Color Burn, Exclusion | Arithmetic/blend operation combining source color with Strobe Color when Strobe is Operates On Color Only. |
| random_seed | int | 1 | 0..99999 | Seed for the per-frame probability roll. |

## Notes and limits
Adobe documents the controls qualitatively and does not publish defaults, ranges or the operator list; NinoCut's defaults (white strobe, Duration 0.1 s, Period 1.0 s, Probability 1, Operates On Color Only, Add, Blend 0, seed 1), the 14 operators above, the half-open schedule and the per-frame hash roll are documented NinoCut choices. Random Seed is a NinoCut addition for reproducible probability rolls. Deterministic: there is no ambient clock or randomness; identical frame/index/parameters always render identically. Per-pixel cost is O(1) arithmetic.