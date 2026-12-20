# BCC+ Spill Remover

NinoCut MainFX effect `com.themikudev.mainfx.bcc_spill_remover` - a clean-room remake of the Boris FX Continuum 2027 **BCC+ Spill Remover** (BCC Key and Blend), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the foreground with spill (straight RGB is recovered by unpremultiplying, alpha is preserved). The optional **`background`** input is only read by the *Light Wrap* mode. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Early-out.** If `amount == 0` and `spill_tone_mix == 0`, or the source alpha is 0, the source passes through unchanged.
2. **Screen channel and color.** `screen_color` (K, default #00ff00) supplies the tint. `screen_type` picks the scanned screen channel: green → G, blue → B, red → R, custom → the dominant channel of K. Call the scanned channel value `Cs` and the other two values `o1, o2` (high = max, low = min).
3. **Reference.** `bias` (-100..100) selects `ref = mix(low, high, 0.5 + 0.5*bias/100)`. If `bias_fixed_channel` is Red/Green/Blue, `ref` is that fixed channel value instead. The raw spill estimate is `e = clamp((Cs - ref)/max(Cs, 1e-4), 0, 1)`.
4. **Removal modes** (full-strength result before Amount):
   - **Despill** (default): `Cs' = Cs - max(Cs - ref*ratio, 0)`.
   - **Channel Limit**: `Cs' = Cs - max(Cs - ref*channel_limit/100, 0)` (Spill Ratio ignored).
   - **Spill Replace**: removed `rem = max(Cs - ref*ratio, 0)` is taken from the screen channel and added to the other two channels with Bias weights (`wHigh = 0.5 + 0.5*bias/100`, larger channel gets `wHigh`), clamped 0..1.
   - **Light Wrap**: `base = Cs - max(Cs - ref*ratio, 0)`, then the screen channel is mixed toward the wrap tint by `clamp(ratio * e * 0.5, 0, 1)`. Wrap tint = K blended with the optional background's straight color weighted by its alpha; without a background it is K.
   - **Classic Continuum** (bool, overrides the mode): `Cs' = Cs - max(Cs - max(o1,o2)*ratio, 0)`.
   `ratio = spill_ratio/100`. Spill Ratio 0 removes the screen channel completely (complementary tint: magenta for green, yellow for blue), 100 limits it to the reference, 200 generally leaves the foreground unchanged.
5. **Amount.** Each straight RGB channel is `mix(original, processed, amount/100)`.
6. **Spill Tone Mix / Range.** Tone gate `g = 1 - smoothstep(range, min(1, range+0.25), e)` (1 when range = 100%), tone weight = `(spill_tone_mix/100) * g`; final straight color is mixed toward K by that weight. Low-spill foreground (skin, wardrobe) gets the tint back, heavily spilled pixels are excluded unless the range is raised.
7. **Re-premultiply.** Final straight RGB is multiplied by the original source alpha.

### Clean-room approximations and limits

- The public research notes list 19 controls (Amount; Spill Replace Mode; Channel Limit; Classic Continuum; Screen Type green/blue/red; Bias; Bias Fixed Channel; Screen Color; Spill Ratio; Spill Tone Mix; Spill Tone Range; GPU Rendering options) without option lists, formulas or defaults. The four mode names (Despill, Channel Limit, Spill Replace, Light Wrap), the reference/removal/tone formulas, and all numeric defaults/ranges are clean-room choices built to match the documented Spill Ratio behavior (0 = complementary tint, 200 = unchanged) and tone-mix intent.
- **Channel Limit** is modeled as a float ceiling factor (0..200%) used by the Channel Limit mode; **Bias Fixed Channel** options are None / Red / Green / Blue; **Screen Type** adds `custom` (dominant channel of Screen Color) to the documented green / blue / red entries.
- The optional `background` input implements the documented "color or image light wrap": image wrap is a per-pixel tint replacement in spill areas, not a blurred spatial wrap.
- GPU Rendering is a parity no-op; Mocha / Pixel Chooser / Compare Mode host controls are omitted.
- **Taps / fuel:** one shader pass, no loops; 4 channel reads for the source, plus 4 for the optional background only in Light Wrap mode when available. Constant bounded arithmetic, far inside the host budget.

## Parameters

| Name | Type | Default | Range / Options | Group | Animatable |
| --- | --- | --- | --- | --- | --- |
| amount | float | 100 | 0..100 | Effect controls | yes |
| spill_replace_mode | enum | Despill | Despill, Channel Limit, Spill Replace, Light Wrap | Effect controls | no |
| channel_limit | float | 100 | 0..200 | Effect controls | yes |
| classic_continuum | bool | false | - | Effect controls | no |
| screen_type | enum | green | green, blue, red, custom | Effect controls | no |
| bias | float | 0 | -100..100 | Effect controls | yes |
| bias_fixed_channel | enum | None | None, Red, Green, Blue | Effect controls | no |
| screen_color | color | #00ff00 | - | Effect controls | yes |
| spill_ratio | float | 100 | 0..200 | Effect controls | yes |
| spill_tone_mix | float | 0 | 0..100 | Effect controls | yes |
| spill_tone_range | float | 50 | 0..100 | Effect controls | yes |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect controls | no |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| background | background | no | Optional background/light-wrap image (RGBA8 premultiplied) sampled 1:1 at (x, y). Only used by the Light Wrap mode: its straight color, weighted by its alpha, replaces Screen Color as the wrap tint. Supply with --effect-input background=bg.png. |

## Presets

`green_screen_standard`, `blue_screen_standard`, `red_screen_standard`, `classic_green`, `green_spill_replace`, `green_light_wrap`, `channel_limit_tight`, `over_suppress_magenta`, `gentle_cleanup`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_spill_remover --check --json
Build.exe --dir plugins/bcc_spill_remover --out dist/bcc_spill_remover.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_spill_remover --effect-preset green_light_wrap --effect-input background=bg.png`. MIT license.
