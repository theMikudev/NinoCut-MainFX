# BCC Cross Melt

NinoCut MainFX effect `com.themikudev.mainfx.bcc_cross_melt` - a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC Cross Melt** (BCC Transitions). It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

BCC Cross Melt post-processes an underlying dissolve with auto-animating displacement, blur and lighting to create a stylized melting or dreamlike transition between two clips. Documented controls cover displacement channel and smoothness, Distant/Point lighting, blur duration, dissolve duration and ease tuning.

### Clean-room model

1. **Inputs / output**: source is the outgoing clip (premultiplied RGBA); required input `to` is the incoming clip. Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: completion 0 returns source unchanged; completion 100 returns `to` unchanged. All timing, displacement, blur and lighting math is bypassed at both endpoints.
3. **Underlying dissolve**: `d = clamp(0.5 + (t - 0.5)/dd, 0, 1)` where `t = completion/100` and `dd = max(Dissolve Duration/100, 0.0001)`; duration 100 dissolves across the full transition, lower values concentrate it around the midpoint. The base is the premultiplied mix `mix(source, to, d)` in straight-channel-equivalent form.
4. **Effect amount**: Ease In blends `t` toward `t^2`; Ease Out then blends toward `1-(1-u)^2`. The melt/lighting hump is `pow(max(4u(1-u), 0.000001), 1 + Ease Mid/100)`, zero at the ends and one at the midpoint.
5. **Displacement map**: the selected channel (Rec.709 Luma, Red, Green or Blue) is extracted from the center dissolved sample at `(x,y)` and from four axis neighbors at radius `r = 1 + Smoothness/100 * max(3, 0.02*max(width,height))` pixels. All map taps use nearest sampling. The smoothed map is `mix(center, (right+left+down+up)/4, Smoothness/100)`.
6. **Melt displacement**: `dx = (map - 0.5) * 2 * Displacement Amount * hump`, `dy = 0.6 * dx`. The dissolved image is sampled nearest at `(x+dx, y+dy)` (clamped); when the offset is below 0.001 px the center sample is reused.
7. **Blur**: active window `bwin = clamp(1 - |2t - 1| / max(Blur Duration/100, 0.0001), 0, 1)`; blur radius `r_b = bwin * Blur Amount` pixels. When `r_b >= 0.5` a bounded 5-tap cross blur is evaluated at the displaced coordinate with weights center 0.36 and ±x/±y neighbors 0.16 each; otherwise the displaced sample passes through.
8. **Lighting**: when Light On, the surface normal comes from the displacement-map gradient: `N = normalize(-(right-left)*64/(2r), -(down-up)*64/(2r), 1)`. Distant light direction is `(cos(Direction)cos(Elevation), sin(Direction)cos(Elevation), sin(Elevation)+0.05)`, normalized. Point light position interpolates Light Start to Light End by `t * Light Position Animation/100`; its vector is `(light_pos - pixel_uv, height)` with pixel aspect via width/height and height `0.25 + Elevation/90*1.75`, normalized. Diffuse `ndl = max(N·L, 0)` with gain `Diffuse/100 * (1 - 0.35*Metallic/100)`; specular is `pow(max(N·H,0), 1 + 64*(1-Spread/100)^2)` with `H = normalize(L + (0,0,1))` and gain `Specular/100`. Metallic tints specular toward `Light Color * surface RGB`. Result RGB = `base * (0.35 + ndl_gain * Light Color) + SpecularColor * spec_gain * alpha`, clamped to alpha.

### Clean-room approximations and omitted controls

- The research notes name the controls and groups but do not provide internal formulas, defaults or ranges. The 4-neighbor map smoothing, diagonal melt displacement formula, 5-tap cross blur, normal estimation, ambient 0.35, lighting/shading constants, specular exponent mapping and point-light height model are original clean-room approximations; numeric defaults are chosen by MainFX.
- `displace_amount` and `blur_amount` are clean-room amplitude controls: the documented list exposes Displacement Channel and Smoothness but no displacement amplitude or blur radius. `light_position_animation` condenses the documented point-light start/end/auto-animation wording into one travel amount; Light Start/End Position are exposed as vec2 parameters.
- Documented UI-only control `View Ease Curve` and shared Continuum host framework features (Mocha/Pixel Chooser, Compare Mode, Beat Reactor, GPU rendering selector) are not exposed. Displacement and blur depend on `completion` rather than hidden clip-length logic.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. Exact 0/1 return source/to untouched. |
| `displacement_channel` | enum | Luma | Luma / Red / Green / Blue | Color channel of the dissolved image used to build the smooth displacement map; Luma uses Rec.709 weights. |
| `smoothness` | float | 50 | 0..100 percent | Spatial smoothing of the displacement map: 0 uses the raw channel at each pixel, 100 fully uses the 4-neighbor average and widens the sampling radius. |
| `displace_amount` | float | 48 | 0..200 pixels | Clean-room amplitude of the melt displacement at the transition midpoint in pixels; 0 disables displacement. |
| `blur_amount` | float | 16 | 0..100 pixels | Clean-room blur radius in pixels at peak blur; 0 disables the 5-tap blur. |
| `light_on` | bool | true | true / false | Turns the displaced-surface lighting, shading and specular highlight on or off. |
| `light_type` | enum | Distant | Distant / Point | Distant uses Direction and Elevation angles; Point moves from Light Start to Light End across the image plane with Elevation setting its height. |
| `elevation` | float | 45 | 0..90 degrees | Light height above the image plane; for Distant it is the vertical light angle, for Point it scales the light's height above the surface. |
| `direction` | float | 45 | -180..180 degrees | Horizontal azimuth of the Distant light in degrees; 0 points along +x, 90 along +y. |
| `light_start` | vec2 | [0.15,0.25] | normalized XY | Normalized XY start position of the Point light at completion 0. |
| `light_end` | vec2 | [0.85,0.75] | normalized XY | Normalized XY end position of the Point light at completion 100. |
| `light_position_animation` | float | 100 | 0..100 percent | How far the Point light travels from Light Start to Light End across the transition; 100 follows the full path, 0 keeps it at the start. |
| `light_color` | color | #ffffff | color | Color of the simulated diffuse and (un-tinted) specular light. |
| `diffuse` | float | 100 | 0..200 percent | Intensity of the diffuse surface lighting; 100 is full diffuse. |
| `specular` | float | 60 | 0..200 percent | Intensity of specular highlights on the displaced surface. |
| `specular_spread` | float | 50 | 0..100 percent | Width of the specular highlight; lower values give a tighter, glossier highlight, higher values spread it out. |
| `metallic` | float | 20 | 0..100 percent | Tints specular highlights with the surface color and slightly reduces diffuse light for a metallic look. |
| `ease_in` | float | 0 | 0..100 percent | Slows the start of the melt/blur amount curve by blending toward a quadratic ease-in. |
| `ease_mid` | float | 0 | 0..100 percent | Sharpens the melt/blur amount peak in the middle by raising the hump curve to 1 + value/100. |
| `ease_out` | float | 0 | 0..100 percent | Slows the end of the melt/blur amount curve by blending toward a quadratic ease-out. |
| `blur_duration` | float | 100 | 0..100 percent | Fraction of the transition over which the blur is active around the midpoint; 100 spans the whole transition, lower values shorten the blurred window. |
| `dissolve_duration` | float | 100 | 0..100 percent | Fraction of the transition over which the underlying dissolve runs around the midpoint; 100 spans the full transition. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `dreamy_melt` | Halfway melt with a soft 60 px displacement, 18 px blur and gentle white lighting. | `{"completion":50,"smoothness":65,"displace_amount":60,"blur_amount":18,"light_on":true,"elevation":45,"direction":45,"diffuse":100,"specular":55}` |
| `liquid_distant` | Blue-channel driven melt at 40% with strong displacement, high smoothness and glossy metallic glints. | `{"completion":40,"displacement_channel":"Blue","smoothness":85,"displace_amount":95,"blur_amount":8,"light_on":true,"light_type":"Distant","elevation":60,"direction":-45,"diffuse":90,"specular":110,"specular_spread":25,"metallic":45}` |
| `point_glint` | Halfway melt lit by a Point light sweeping from top-left toward top-right with bright tight highlights. | `{"completion":50,"smoothness":55,"displace_amount":35,"blur_amount":10,"light_on":true,"light_type":"Point","elevation":55,"light_start":[0.1,0.1],"light_end":[0.9,0.2],"light_position_animation":100,"diffuse":110,"specular":150,"specular_spread":25,"metallic":30}` |
| `soft_dissolve_blur` | Pure cross-blur dissolve at 50%: no displacement and lighting off, 24 px blur. | `{"completion":50,"smoothness":0,"displace_amount":0,"blur_amount":24,"light_on":false,"blur_duration":100,"dissolve_duration":100}` |
| `breaks_mid` | Symmetric eased melt at 35% with Red-channel map and a short centered blur window. | `{"completion":35,"displacement_channel":"Red","smoothness":40,"displace_amount":70,"blur_amount":14,"light_on":true,"elevation":35,"direction":120,"diffuse":100,"specular":70,"ease_in":35,"ease_out":35,"ease_mid":40,"blur_duration":60,"dissolve_duration":80}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 and 100 take early-outs (source return / four nearest `to` taps). The active path has no loops or extra passes: center RGBA sample (2 nearest taps), 4 map-neighbor RGBA samples (8 nearest taps), optional displaced RGBA sample (2 nearest taps, skipped when unmoved), optional 5-tap cross blur (10 nearest taps, skipped when blur radius < 0.5 px), and direct lighting arithmetic. Worst case is 22 nearest RGBA taps (88 channel reads) per pixel; per-pixel cost is constant and independent of resolution. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
