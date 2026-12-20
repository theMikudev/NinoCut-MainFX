# BCC Twister

NinoCut MainFX effect `com.themikudev.mainfx.bcc_twister` - a clean-room remake of the Boris FX Continuum 2027 **BCC Twister** (BCC Transitions), implemented only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

Source is the outgoing clip; the required input **`to`** is the incoming clip. Output is premultiplied RGBA8 at source dimensions.

## Behavior

1. **Exact endpoints.** `completion <= 0` returns source; `completion >= 100` returns `to`. Both early-outs bypass all twisting, sampling and shadow work.
2. **Eased progress.** `t = completion/100`; `u` blends toward `t^2` (Ease In) then toward `1-(1-u)^2` (Ease Out). The midpoint envelope is `env = max(4u(1-u), 0)`.
3. **Twist model.** Around the axis through `center`:
   - Vertical axis: `u_raw = (y-cy)/(height/2)` (along), `v_out = (x-cx)/(width/2)` (across).
   - Horizontal axis: `u_raw = (x-cx)/(width/2)`, `v_out = (y-cy)/(height/2)`.
   - Each slice gets the rotation angle `angle = pi * u + radians(twist) * u_raw * env`. At progress 0 the angle is 0 (full front face); at progress 1 it reaches pi (full rear face) because the extra twist term vanishes at both ends.
4. **Faces and coverage.** A slice rotating around the axis projects its card width by `|cos(angle)|`. Front faces (`cos > 0`) sample the outgoing source at across coordinate `v_in = v_out / cos`; back faces (`cos < 0`) sample `to` at `v_in = -v_out / cos` (pre-mirrored, so it lands unmirrored at pi). Pixels beyond `|v_in| > 1` or near edge-on (`|cos| < 0.02`) show the `to` backdrop. The card edge is anti-aliased over about one pixel.
5. **In-Plane Twist.** A rotation of the sample position around the center by `radians(in_plane_twist) * u_raw * env` adds the tight wrung / spiral motion inside the image plane. All card samples are nearest (filter 0) with clamp edges.
6. **Shading.** Edge-on darkening `mix(1, 0.45 + 0.55*|cos|, Shading/100)` plus a grazing sheen `pow(|sin(angle)|, 6) * 0.30 * Shading/100` added premultiplied by the sample alpha.
7. **Drop shadow.** When Drop Shadow On and the card does not fully cover a pixel, a 5-tap average of front-face coverage at the shadow-offset position (+/- Shadow Softness taps) darkens the backdrop toward shadow_color by Shadow Strength. The card is composited over that backdrop.

### Clean-room approximations and limits

- The research notes confirm the BCC Twister table (Drop Shadow Group: On, Color, Strength, Direction, Distance, Softness; Animation Tuning: Ease In, Ease Out, View Ease Curve) and its purpose ("imitating a tight twisting motion within the image plane... gradually revealing the incoming layer on the reverse side exposed by the twist"), but publish no formulas, axis menu, defaults or ranges. The slice-rotation model, axis options, Twist, In-Plane Twist, Center, Shading, numeric defaults/ranges and shadow formula are original clean-room choices.
- The shadow is a bounded 5-tap mask average of front-face coverage; softness above a few pixels shows discrete taps. Large twist magnitudes can create many alternating front/back stripes (aliasing is only reduced at the card boundary, sampling is nearest).
- HUD-only View Ease Curve and shared host controls are omitted.
- **Taps / fuel:** single shader, no passes; one card texel per pixel plus 5 coverage evaluations only on partially covered pixels with shadows on. Constant bounded work, inside the host budget (200M + 1024 per pixel, capped at 2B).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 | Main |
| axis | enum | Vertical | Vertical, Horizontal | Twist |
| twist | float | 360 | -720..720 deg | Twist |
| in_plane_twist | float | 90 | -360..360 deg | Twist |
| center | vec2 | [0.5, 0.5] | vec2 | Twist |
| shading | float | 45 | 0..100 | Twist |
| drop_shadow_on | bool | true | bool | The Drop Shadow Group |
| shadow_color | color | #000000 | color | The Drop Shadow Group |
| shadow_strength | float | 60 | 0..100 | The Drop Shadow Group |
| shadow_direction | float | 135 | -180..180 deg | The Drop Shadow Group |
| shadow_distance | float | 18 | 0..100 px | The Drop Shadow Group |
| shadow_softness | float | 10 | 0..100 px | The Drop Shadow Group |
| ease_in | float | 20 | 0..100 | Animation Tuning Group |
| ease_out | float | 20 | 0..100 | Animation Tuning Group |

Full descriptions live in `marketplace.json`.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming clip revealed on the reverse side and in edge-on gaps. |

## Presets

`half_twist`, `tight_corkscrew`, `horizontal_roll`, `soft_shadow`, `flat_graphic`, `three_quarter`, `full`.

## Build and test

```pwsh
Build.exe --dir plugins/bcc_twister --check --json
Build.exe --dir plugins/bcc_twister --out dist/bcc_twister.wasm --no-package --json
```

Example: `--effect-plugin com.themikudev.mainfx.bcc_twister --effect-preset tight_corkscrew --effect-input to=shot2.png`. MIT license.
