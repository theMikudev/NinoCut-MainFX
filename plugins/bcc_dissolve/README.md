# BCC+ Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Dissolve** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both early-outs bypass the dissolve and grading.
2. **Animation Tuning Group.** Progress `t = completion / 100` is shaped by Ease In (`mix(t, t^2, ease_in)`), Ease Out (`mix(u, 1-(1-u)^2, ease_out)`) and Ease Mid (smoothstep blend). Dissolve Duration `dd` (0..100, mapped to `max(dd/100, 0.0001)`) times the underlying dissolve: `d = clamp(0.5 + (u - 0.5)/dd, 0, 1)`. Lower values concentrate the cut around the midpoint; 100 spans the whole transition.
3. **Dissolve.** Source and `to` are mixed per channel by `d`; alpha is clamped to 0..1.
4. **Color Correct Group.** Channel gains (Red/Green/Blue), Temperature (+/-20% red/blue), Cyan/Magenta (+/-10% red/blue vs green), Rec.709 saturation, hue rotation, brightness offset, contrast around 0.5 and gamma `pow(x, 1/gamma)` are applied on unpremultiplied color and recombined with alpha. The grade is weighted by the midpoint envelope `4*d*(1-d)` so it peaks in the middle and lands seamlessly on both endpoints. Neutral values bypass the math.

### Clean-room approximations and limits

- The research notes list 16 controls in 3 groups (Color Correct: Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue; Animation Tuning: Ease In, Ease Mid, Ease Out, Dissolve Duration, OSC Enable, GPU Rendering), but publish no formulas, defaults or ranges. Easing hull, midpoint envelope weighting, grade constants and all numeric defaults/ranges are clean-room choices.
- HUD-only OSC Enable, GPU Rendering and shared host controls (Mocha/Pixel Chooser, Compare Mode, Mix with Original, Preserve Alpha) are omitted.
- **Taps / fuel:** one shader pass, no loops or passes; at most 2 nearest input reads per channel per pixel (source + `to`) and 8 channel reads total. Constant bounded work, far inside the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| hue | float | 0 | -180..180 | Color Correct Group |
| saturation | float | 100 | 0..400 | Color Correct Group |
| brightness | float | 0 | -100..100 | Color Correct Group |
| contrast | float | 100 | 0..400 | Color Correct Group |
| gamma | float | 1 | 0.1..4 | Color Correct Group |
| temperature | float | 0 | -100..100 | Color Correct Group |
| cyan_magenta | float | 0 | -100..100 | Color Correct Group |
| red | float | 100 | 0..400 | Color Correct Group |
| green | float | 100 | 0..400 | Color Correct Group |
| blue | float | 100 | 0..400 | Color Correct Group |
| ease_in | float | 0 | 0..100 | Animation Tuning Group |
| ease_mid | float | 0 | 0..100 | Animation Tuning Group |
| ease_out | float | 0 | 0..100 | Animation Tuning Group |
| dissolve_duration | float | 100 | 0..100 | Animation Tuning Group |

Full descriptions live in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip dissolved in. |

## Presets

`halfway`, `soft_warm`, `cool_fade`, `gentle_ease`, `centered_cut`, `slow_start`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_dissolve --check --json
Build.exe --dir plugins/bcc_dissolve --out dist/bcc_dissolve.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_dissolve --effect-preset soft_warm --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
