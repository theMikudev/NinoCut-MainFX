# BCC Multi-Stripe Wipe

NinoCut MainFX effect `com.themikudev.mainfx.bcc_multi_stripe_wipe` - a clean-room remake of the documented Boris FX Continuum 2027 effect **BCC Multi-Stripe Wipe** (BCC Transitions), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Multi-Stripe Wipe is documented as a Horizontal or Vertical Blind-style wipe with extensive controls for randomizing stripe parameters, an optional linear Gradient group and Ease In/Out animation tuning.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Progress and ease**: `progress` 0..1 with quadratic Ease In then Ease Out blends. Exact 0 returns source and exact 1 returns `to`.
3. **Blind coordinate**: for Horizontal, coordinate t = (y+0.5)/height; for Vertical, t = (x+0.5)/width. Multiply by rounded `stripes` to get stripe index i = floor(s) and local offset q = fract(s)-0.5.
4. **Randomization**: mode selects Width (1), Position (2), Coherent Position (3), Position and Width (4) or Coherent Pos and Width (5). Width uses hash1(i,...); Position uses hash1(i,...) for non-coherent modes and smooth noise1(i*0.37,...) for coherent modes. `randomize_amount` scales both, then `width_amount` scales width deviation (up to +/-80%) and `position_amount` shifts stripe center up to +/-0.42 of a period. `morph_rate * time` advances the hash seed so the pattern auto-animates.
5. **Local reveal**: local progress c_local = clamp((c + bias*(1-c)) / max((stripe_width/100) * widthScale, 0.02), 0, 1). Shift scales down as (1-c_local) so each stripe completes cleanly. The half-width is 0.5*c_local and distance is abs(q - shift*(1-c_local)); edge half-width is max(softness/100*0.25, 0.002), and m = 1-smoothstep(hw-aa, hw+aa, d); when c_local reaches 1 the stripe is fully revealed.
6. **Gradient**: with Gradient On, projection along `gradient_angle` normalized to 0..1 adds gradient_amount/100*(g01-0.5)*0.6*(1-c) bias.
7. **Mix**: output = mix(source, to, m) in premultiplied RGBA.

### Clean-room approximations and omitted controls

- The research table lists the Randomize, Gradient and Animation Tuning groups and their option names but not internal formulas, numeric defaults, or an explicit completion/Stripes/Softness control. The blind coordinate, hash/noise randomization, coherent noise, width/position mapping, stripe completion curve, gradient bias and ease curves are clean-room parameterizations; numeric defaults are chosen by MainFX.
- Coherent Position is modeled with smooth value noise over the stripe index, giving each successive stripe a correlated offset but not an exact cumulative sum.
- UI-only View Ease Curve and shared Continuum host features (Mocha, PixelChooser, Compare Mode, GPU Rendering, Beat Reactor) are not exposed.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `progress` | float | 0 | 0..1 0..1 | Transition progress from 0 (source only) to 1 (the to image only); animate Progress from 0 to 1 to run the wipe. Exact 0 returns the source and exact 1 returns to, bypassing gradient/ease. |
| `orientation` | enum | "Horizontal" | Horizontal / Vertical | Blind direction: Horizontal reveals in horizontal slats stacked vertically; Vertical reveals in vertical slats side by side. |
| `stripes` | int | 12 | 2..100 stripes | Number of parallel blind stripes across the frame. |
| `stripe_width` | float | 100 | 1..100 percent | Target fraction of each stripe period opened during the wipe; smaller values leave wider gaps, with complete coverage at progress 1. |
| `softness` | float | 15 | 0..100 percent | Softness of each stripe's moving edge in local stripe-period units. |
| `randomize` | enum | "Off" | Off / Width / Position / Coherent Position / Position and Width / Coherent Pos and Width | Type of randomization: Off, Width, Position, Coherent Position (adds each stripe's offset to the previous stripe), Position and Width, or Coherent Pos and Width. |
| `randomize_amount` | float | 50 | 0..100 percent | Master amount of randomization applied to the corresponding parameter; 0 disables randomization while keeping the selected mode. |
| `position_amount` | float | 50 | 0..100 percent | Amount of per-stripe position randomization (used by Position, Coherent Position, Position and Width and Coherent Pos and Width). |
| `width_amount` | float | 50 | 0..100 percent | Amount of per-stripe width randomization (used by Width, Position and Width, and Coherent Pos and Width). |
| `seed` | float | 0 | 0..10000 seed | Adds additional randomization to the stripe pattern; identical seeds give repeatable results. |
| `morph_rate` | float | 0 | 0..10 x | Auto-animates the randomization of the stripes over time; 0 keeps the random pattern fixed. |
| `gradient_on` | bool | false | true / false | Enables modulating the wipe shape by an additional linear gradient. |
| `gradient_amount` | float | 50 | 0..100 percent | Intensity of the linear gradient modulation. |
| `gradient_angle` | float | 0 | -360..360 degrees | Direction of the linear gradient ramp in degrees; 0 ramps left to right. |
| `ease_in` | float | 0 | 0..100 percent | Controls how quickly or slowly the effect amount increases at the beginning of the transition (0 = linear, 100 = full quadratic ease-in). |
| `ease_out` | float | 0 | 0..100 percent | Controls how quickly or slowly the effect amount decreases at the end of the transition (0 = linear, 100 = full quadratic ease-out). |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `tidy_blinds` | Even horizontal blind slats opening from their centers. | progress=0.5, orientation=Horizontal, stripes=12, stripe_width=90, softness=10 |
| `vertical_random_width` | Vertical stripes with randomized widths and a fixed seed. | progress=0.6, orientation=Vertical, stripes=16, randomize=Width, randomize_amount=70, width_amount=65, seed=12 |
| `drifting_positions` | Randomized position and width with slow automatic morphing. | progress=0.55, orientation=Horizontal, stripes=20, stripe_width=80, randomize=Position and Width, randomize_amount=60, position_amount=60, width_amount=40, seed=42, morph_rate=0.5 |
| `coherent_curtain` | Vertical coherent position and width randomization with a soft edge. | progress=0.5, orientation=Vertical, stripes=24, stripe_width=85, randomize=Coherent Pos and Width, randomize_amount=75, position_amount=70, width_amount=50, softness=25, seed=7 |
| `gradient_morph` | Coherent positions morphing over time with a diagonal gradient bias and symmetric ease. | progress=0.5, orientation=Horizontal, stripes=18, stripe_width=80, randomize=Coherent Position, randomize_amount=80, position_amount=90, morph_rate=1.2, gradient_on=true, gradient_amount=75, gradient_angle=30, ease_in=25, ease_out=25 |
| `fine_eased` | Fine 44-slat blind with narrower open width, soft edges and asymmetric ease. | progress=0.65, orientation=Horizontal, stripes=44, stripe_width=70, softness=30, ease_in=50, ease_out=20, seed=99 |
| `full` | Progress 1: output is the to image only. | progress=1 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Single pass, closed-form per-pixel hash/noise math with no loops or extra passes; active transition does four nearest `to` taps. Fuel use is constant per pixel and independent of resolution. Build validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is left to the suite harness.

License MIT.
