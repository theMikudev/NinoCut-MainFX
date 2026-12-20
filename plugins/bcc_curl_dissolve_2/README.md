# BCC Curl Dissolve 2

NinoCut MainFX effect `com.themikudev.mainfx.bcc_curl_dissolve_2` - a clean-room, single-pass **original** second-generation curl dissolve for the BCC Transitions category. It was implemented only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior and clean-room scope

The consulted Continuum 2027 research notes document **BCC+ Curl Dissolve** (region warp with light and chromatic controls) and classic **BCC Curl Dissolve** (Region Animation Group, Color Group, Animation Tuning Group), but contain **no separate control list for "BCC Curl Dissolve 2"**. This plugin therefore is an original, clearly specified successor rather than a reconstruction of an undocumented vendor control table:

- It adopts the **documented classic BCC Curl Dissolve region-animation vocabulary** - Animation Type (None / Out / In / Out & In / In & Out), Region Type (Circle / Line), Direction, Softness, Center Point, Brightness Peak, Contrast Peak, Glow Ease In/Mid/Out and Dissolve Duration - as its skeleton.
- It replaces the undocumented "curl" portion with explicitly named, original curl-noise controls (Curl Amount, Curl Scale, Curl Speed, Twist, Flow Angle, Random Seed, Edge Mode).
- It is distinct from the suite's `bcc_curl_dissolve` (which remakes BCC+ Curl Dissolve with 3x3 warp regions, bulge/spherize lighting and chromatic separation).

### Clean-room model

1. **Inputs / output**: implicit `source` is the outgoing clip, required input `to` is the incoming clip (premultiplied RGBA). Output is premultiplied RGBA8 at source dimensions.
2. **Early-outs**: `completion` 0 returns source unchanged; `completion` 100 returns `to` unchanged (warp, glow and dissolve bypassed) using nearest taps.
3. **Progress / envelope**: `t = completion/100`; `u = mix(t, t*t, GlowEaseIn/100)`, `u = mix(u, 1-(1-u)^2, GlowEaseOut/100)`, `env = (4u(1-u))^(1 + GlowEaseMid/100)`. Underlying dissolve weight `d = clamp(0.5 + (t - 0.5)/max(Dissolve Duration/100, 0.0001), 0, 1)` uses raw progress.
4. **Region coordinate `r` (0..1)**: Center Point is mapped to pixel coordinates `n * (size - 1)`. Circle: `r = distance(p, center) / (0.5 * diagonal)`, so corners reach 1. Line: `r = |(p - center) . (cos D, sin D)| / (0.5 * (|cos D|*(w-1) + |sin D|*(h-1)))`, i.e. distance from the angled line through Center Point normalized to reach 1 at the frame border.
5. **Region gate `m` (0..1)** with feather half-width `sw = max(Softness/100 * 0.5, 0.001)`:
   - None: `m = 1` everywhere.
   - Out: `f = mix(-sw, 1+2sw, u)`, `m = 1 - smoothstep(f-sw, f+sw, r)` (coverage grows from the center outward; at `u=1` full frame).
   - In: `f = mix(1+2sw, -sw, u)`, `m = smoothstep(f-sw, f+sw, r)` (coverage enters at the outer edge and closes toward the center).
   - Out & In: first half `u < 0.5` uses the Out formula with `u1 = clamp(2u, 0, 1)`; second half rebounds with `g = mix(-sw, 1+2sw, clamp(2u-1, 0, 1))`, `m = smoothstep(g-sw, g+sw, r)` (coverage recedes from the center outward).
   - In & Out: first half uses the In formula with `u1 = clamp(2u, 0, 1)`; second half rebounds with `h = mix(1+2sw, -sw, clamp(2u-1, 0, 1))`, `m = 1 - smoothstep(h-sw, h+sw, r)` (coverage recedes from the outer edge inward).
   For the two rebound modes `m` is continuous at `u = 0.5` (full coverage) and returns to 0 at `u = 1`.
6. **Curl field**: cell size `cell = max(min(width,height)/(4*Curl Scale), 1.5)`; grid `(gx, gy) = (x/cell, y/cell)`; drift `dr = u * Curl Speed * 1.5` along Flow Angle; `(px, py) = (gx + cos(flow)*dr, gy + sin(flow)*dr)`. A scalar potential `psi = fbm2(px, py, seed+3, 2)` is sampled at `px +/- 0.06` and `py +/- 0.06`; the divergence-free curl direction is `(dpsi/dy, -dpsi/dx) * 1.6`, clamped to length 1. Twist `tw = (Twist/180) * 0.85` blends this direction linearly toward the unit tangent around Center Point, and the result is clamped to length <= 1.
7. **Displacement**: `amp = Curl Amount * env * m`; warped position `(x + dirx*amp, y + diry*amp)`. Both clips are sampled nearest at that position and mixed with `d`. Edge Mode: Clamp (host wrap 0), Transparent (zero when the nearest coordinate is outside `[-0.5, size-0.5]`), Repeat (wrap 1), Reflect (mirror wrap 2).
8. **Glow peak**: gate = 1 for Animation Type None, otherwise `4m(1-m)` (peaks at the feathered region front, zero deep inside/outside); `glow = env * gate`. Unpremultiplied color is transformed by contrast `1 + ContrastPeak/100 * glow` around 0.5 and then brightness gain `1 + 0.9 * BrightnessPeak/100 * glow`, clamped and re-premultiplied. Glow is skipped when both peaks are 0 or `glow = 0`.
9. **Premultiplication**: RGB is clamped to alpha at the output.

### Clean-room approximations

- "BCC Curl Dissolve 2" has no dedicated entry in the consulted research notes; all controls beyond the classic documented region/color/easing names, plus every formula, default and range, are original MainFX choices. It is not a Bit-exact or control-exact replica of any specific vendor version.
- The region sweep gates **curl displacement and glow**, not a hard wipe of `to`; the cross-dissolve itself is governed by Dissolve Duration (so rebound modes Out & In / In & Out can retract their curl zone while the dissolve continues).
- Curl noise is a 2-octave fbm potential sampled with 4 finite differences per pixel; it is smooth but not a true fluid simulation, and nearest sampling can produce visible pixel snapping at large Curl Amount.
- Twist is a linear blend toward tangential rotation, not a physically consistent vorticity field.
- View Ease Curve, OSC Enable and GPU Rendering from the classic documentation are UI/host-only controls and are not exposed.

## Parameters

| Name | Type | Default | Range / options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `completion` | float | 0 | 0..100 percent | Main | Transition progress from 0 (source only) to 100 (to only); animate this parameter to run the transition. |
| `animation_type` | enum | "None" | None / Out / In / Out & In / In & Out | Region Animation Group | Region sweep driven by the eased progress: None affects the whole image at once, Out expands from the center point, In contracts from the outer edge, Out & In expands then rebounds inward, In & Out contracts inward then rebounds outward. |
| `region_type` | enum | "Circle" | Circle / Line | Region Animation Group | Region shape: Circle (radial distance from Center Point) or Line (distance from an angled line through Center Point, producing a letterbox-style sweep). |
| `direction` | float | 0 | -360..360 deg | Region Animation Group | Angle of the Line region in degrees, clockwise from +X; only used when Region Type is Line. |
| `softness` | float | 30 | 0..100 percent | Region Animation Group | Feather width of the region front as a percentage of the region's normalized extent; 0 gives a nearly hard front. |
| `center_point` | vec2 | [0.5,0.5] | x, y in 0..1 | Region Animation Group | Center of the Circle or pivot of the Line region in normalized picture coordinates (0..1). |
| `curl_amount` | float | 45 | 0..200 px | Curl Group | Peak displacement in pixels at the midpoint of the transition; the envelope and region gate scale it down to zero. |
| `curl_scale` | float | 1 | 0.25..4 x | Curl Group | Frequency of the curl-noise potential: the noise cell side is min(width, height) / (4 * Curl Scale). |
| `curl_speed` | float | 1 | 0..5 x | Curl Group | Rate at which the curl field drifts along Flow Angle as the transition advances. |
| `twist` | float | 60 | 0..180 deg | Curl Group | Blend from pure divergence-free curl noise (0) to a tangential swirl around Center Point (180). |
| `flow_angle` | float | 0 | -360..360 deg | Curl Group | Direction in which the curl-noise field drifts over the transition, clockwise from +X. |
| `random_seed` | int | 1 | 0..9999 | Curl Group | Deterministic seed for the curl-noise potential. |
| `edge_mode` | enum | "Clamp" | Clamp / Transparent / Repeat / Reflect | Curl Group | How warped samples outside the frame are handled: Clamp edge pixels, return zero (transparent), Repeat/Wrap periodically, or Reflect mirrored. |
| `brightness_peak` | float | 35 | 0..200 percent | Color Group | Maximum brightness boost at the glow peak (percent added to the transition colors); 0 disables the brightening. |
| `contrast_peak` | float | 45 | 0..200 percent | Color Group | Maximum contrast boost at the glow peak around mid-gray; 0 disables the contrast change. |
| `glow_ease_in` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the start of the curl and glow envelope by blending progress toward a quadratic ease-in. |
| `glow_ease_mid` | float | 0 | 0..100 percent | Animation Tuning Group | Shapes the middle of the envelope: higher values hold curl and glow stronger for longer (env = (4u(1-u))^(1+mid)). |
| `glow_ease_out` | float | 0 | 0..100 percent | Animation Tuning Group | Slows the end of the curl and glow envelope by blending progress toward a quadratic ease-out. |
| `dissolve_duration` | float | 100 | 0..100 percent | Animation Tuning Group | Width of the underlying cross-dissolve in transition-progress units; 100 spans the whole transition, smaller values concentrate the dissolve in the middle. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `to` | image | yes | Incoming shot B / revealed image, supplied with `--effect-input to=<image>`. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `circle_out_curl` | Halfway circular Out sweep with medium curl, 60 degree twist and moderate glow peak. | `{"completion":50,"animation_type":"Out","region_type":"Circle","softness":40,"curl_amount":55,"curl_scale":1,"curl_speed":1,"twist":70,"brightness_peak":35,"contrast_peak":45}` |
| `line_in_twist` | Halfway vertical Line sweep moving inward with strong swirl and a faster, larger curl field. | `{"completion":50,"animation_type":"In","region_type":"Line","direction":90,"softness":20,"curl_amount":50,"curl_scale":1.5,"curl_speed":1.5,"twist":120}` |
| `out_and_in_soft` | Halfway soft Out & In rebound with wide regions and a tighter underlying dissolve. | `{"completion":50,"animation_type":"Out & In","region_type":"Circle","softness":60,"curl_amount":40,"curl_scale":0.75,"curl_speed":1.5,"twist":40,"dissolve_duration":80}` |
| `in_and_out_fast` | Halfway angled Line In & Out rebound with fast, finely scaled twist. | `{"completion":50,"animation_type":"In & Out","region_type":"Line","direction":30,"softness":25,"curl_amount":65,"curl_scale":2,"curl_speed":2,"twist":100}` |
| `global_curl` | Halfway whole-image curl (Animation Type None) with light glow and no region sweep. | `{"completion":50,"animation_type":"None","curl_amount":35,"curl_scale":1.25,"twist":55,"brightness_peak":25,"contrast_peak":35}` |
| `transparent_warp` | Halfway circular Out sweep with transparent edges, larger curl and symmetric ease. | `{"completion":50,"animation_type":"Out","region_type":"Circle","softness":50,"curl_amount":80,"edge_mode":"Transparent","glow_ease_in":20,"glow_ease_out":20}` |
| `full` | 100%: output is the to image only. | `{"completion":100}` |

## Fuel budget and verification

SDK 1.8.0 gives `min(2,000,000,000, 200,000,000 + width*height*1024)` fuel per call. Exact completion 0 returns the source immediately; exact completion 100 performs four nearest `to` taps and nothing else. The active path is a single pass with no extra passes and no loops: region math, four `fbm2(..., 2)` potential samples (8 value-noise evaluations), then 4 nearest source channels plus 4 nearest `to` channels = 8 nearest reads. The glow block runs only when a peak is nonzero and adds arithmetic only. Fuel is constant per pixel for fixed parameters and independent of the region animation mode. Built and validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is performed by the suite harness.

License MIT.
