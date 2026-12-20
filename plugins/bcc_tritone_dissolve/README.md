# BCC Tritone Dissolve

NinoCut MainFX effect `com.themikudev.mainfx.bcc_tritone_dissolve` - a clean-room remake of the Boris FX Continuum 2027 **BCC Tritone Dissolve** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming (reveal) clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both render paths early-out without tinting.
2. **Hump envelope.** `t = completion/100`; the eased value `u` blends toward `t^2` (Ease In), toward `1-(1-u)^2` (Ease Out) and toward smoothstep (Ease Mid). The color-effect envelope is `env = (4u(1-u))^(1 + Ease Mid)`: zero at 0/100 and peaking mid-transition, so all tint/levels/blend changes auto-animate in and out.
3. **Underlying dissolve.** `d = clamp(0.5 + (t - 0.5)/max(Dissolve Duration/100, 0.0001), 0, 1)`. 100 dissolves across the whole range; smaller values concentrate the dissolve around the midpoint.
4. **Per-clip tritone pipeline** (applied to premultiplied clip colors after unpremultiplying; alpha 0 maps to 0 or 1 for inverse channels):
   - **Input Channel**: Rec.709 luma, Red, Green, Blue or their inverse variants.
   - **Levels/gamma**: `v = clamp((v - Input Black)/(Input White - Input Black), 0, 1)`, then `pow(v, 1/Gamma)`. Input White is kept at least Input Black + 1%.
   - **Reverse Colors**: `v = 1 - v`.
   - **Tritone map**: below Midpoint, mix Shadow Color -> Midpoint Color by `v/Midpoint`; above, mix Midpoint Color -> Highlight Color by `(v-Midpoint)/(1-Midpoint)`.
   - **Apply Mode**: blends the original clip with the tritone result using Normal, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken or Lighten.
   - **Filter Apply Mix** and **env** combine into one strength: `final = mix(base, blend(mode, base, tritone), Filter Apply Mix/100 * env)`.
   - **Apply Tint To**: Both processes source and `to`; Source leaves `to` untoned; Reveal leaves source untoned.
5. **Dissolve** mixes the tinted/untoned premultiplied clips by `d` with their alphas.
6. **The Color Group peaks** are applied to the dissolved straight color: Brightness offset `Brightness Peak/100 * env`, contrast factor `1 + Contrast Peak/100 * env` around 0.5, saturation factor `max(0, 1 + Saturation Peak/100 * env)` around Rec.709 luma. Output is clamped and re-premultiplied.

### Clean-room approximations and limits

- The research notes confirm the 15 documented controls and three groups (Color: Brightness/Contrast/Saturation Peak; Extras: Apply Tint To, Input Black/White, Gamma, Reverse Colors, Apply Mode, Filter Apply Mix; Animation Tuning: Blur Ease In/Mid/Out, Dissolve Duration, View Ease Curve), but publish no defaults, ranges, curves, mode list or formulas. Tritone colors, Midpoint, Input Channel and all numeric defaults/ranges are clean-room choices modeled after the related BCC Tritone control list. Apply Mode options are a standard 8-mode set; a hump power curve and smoothstep blend implement the eases.
- HUD-only View Ease Curve and shared host controls are omitted.
- **Taps / fuel:** single shader, no passes or image taps; only parameter math and per-pixel color computation. Constant low per-pixel fuel, far below the host budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| shadow_color | color | #13294b | color | Tritone |
| midpoint_color | color | #c0563c | color | Tritone |
| highlight_color | color | #f6e7c8 | color | Tritone |
| midpoint | float | 0.5 | 0.05..0.95 | Tritone |
| input_channel | enum | Luma | Luma, Red, Green, Blue, Luma Inverse, Red Inverse, Green Inverse, Blue Inverse | Tritone |
| reverse_colors | bool | false | bool | Extras Group |
| input_black | float | 0 | 0..100 | Extras Group |
| input_white | float | 100 | 0..100 | Extras Group |
| gamma | float | 1 | 0.1..4 | Extras Group |
| apply_mode | enum | Normal | Normal, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten | Extras Group |
| filter_apply_mix | float | 100 | 0..100 | Extras Group |
| apply_tint_to | enum | Both | Both, Source, Reveal | Extras Group |
| brightness_peak | float | 0 | -100..100 | The Color Group |
| contrast_peak | float | 0 | -100..100 | The Color Group |
| saturation_peak | float | 0 | -100..100 | The Color Group |
| ease_in | float | 0 | 0..100 | Animation Tuning Group |
| ease_mid | float | 0 | 0..100 | Animation Tuning Group |
| ease_out | float | 0 | 0..100 | Animation Tuning Group |
| dissolve_duration | float | 100 | 0..100 | Animation Tuning Group |

Full per-parameter descriptions live in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip dissolved in and optionally toned (Reveal/Both). |

## Presets

`warm_sepia`, `cold_cyan`, `neon_night`, `reverse_gold`, `multiply_mood`, `source_only`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_tritone_dissolve --check --json
Build.exe --dir plugins/bcc_tritone_dissolve --out dist/bcc_tritone_dissolve.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_tritone_dissolve --effect-preset warm_sepia --effect-params '{"completion":50}' --effect-input to=shot2.png`. MIT license.
