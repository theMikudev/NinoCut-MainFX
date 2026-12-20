# StripSlideTransition

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_stripslidetransition` — a single-shader remake of the documented Boris FX Sapphire 2027 **StripSlideTransition** transition (S_StripSlideTransition, category Other Transitions), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_stripslidetransition`
- Output: `rgba8`, dimensions `same` (premultiplied RGBA channels)
- Inputs: implicit `source` (outgoing/current layer) and required image input `to` (`--effect-input to=<image>`; incoming/background layer)
- Presets: 8; parameters: 19

## Behavior

- **Progress** Amount runs 0..1. Effective progress <= 0.000001 returns source RGBA unchanged; >= 0.999999 returns `to` RGBA sampled nearest at the same pixel. **Wipe On from Bg** computes 1 - progress; **Auto Trans** uses frame/(duration*fps - 1) and stays 0 for single-frame renders.
- **Style**: `Slide Off` slides outgoing source strips along +u off-screen while `to` remains fixed underneath; `Slide On` keeps source fixed and slides incoming `to` strips from -u over it; `Side by Side` moves source off along +u while incoming `to` enters from -u beside it. Incoming strips are layered over outgoing strips where both overlap.
- **Strip layout and timing**: rotated u/v coordinates around the frame center; strips across v have nominal width Strip Size and hashed boundary jitter from Randomize Size/Seed; Order ranks departure; each strip eases local progress with Slow Start over duration 1/(1+0.12*Speed).
- **Motion blur**: up to 4 equal-weight nearest taps spread over a trailing shutter of length Motion Blur * 0.04 * span (span = |W cos| + |H sin| + strip_size*H + 4) while the strip moves.
- **Crop / Wrap**: Crop Top/Bottom/Left/Right remove pixels from both input regions (each clamped to 49% of its axis). Inside a clip frame, cropped-out borders are transparent with Wrap=No or filled by tiling/reflecting the crop with Tile/Reflect. Pixels outside the original clip frame never wrap.

## Clean-room math

1. Rotate around center c = ((W-1)/2,(H-1)/2) by theta = radians(Strip Angle): u = dx cos + dy sin (slide axis), v = -dx sin + dy cos (across strips).
2. Layout: s = clamp(Strip Size,0.01,1), r = clamp(Randomize Size,0,1), z = v/H + 0.5 + Strip Shift*s, n0 = floor(z/s), boundaries b_n = n*s + (hash1(n*12.9898 + Seed*17) - 0.5)*2*r*0.42*s. Correct n0 to n0-1 or n0+1 at the jittered edges. Visual coordinate svis = (n+0.5)*s - Strip Shift*s.
3. Order rank: Top Down clamp(svis,0,1); Bottom Up 1 - clamp(svis,0,1); Random hash1(n*7.31 + Seed*17*3.1 + 0.37); Center Out clamp(|svis-0.5|*2,0,1); Edges In 1 - center-out rank.
4. Timing: speed = clamp(Speed,1,1000), D = clamp(1/(1+0.12*speed),0.05,1), p = clamp((Amount - rank*(1-D))/D,0,1), pe = p*mix(1,p,slow_start).
5. Slide offsets: span = |W cos| + |H sin| + Strip Size*H + 4. Source sample axis u_s = u - pe*span + B*f (Slide Off and Side by Side) or u_s = u (Slide On). Incoming sample axis u_i = u + (1-pe)*span + B*f (Slide On and Side by Side) or u_i = u (Slide Off). B = clamp(Motion Blur,0,20)*0.04*span*smoothstep(0,0.05,pe)*(1-smoothstep(0.95,1,pe)); f = k/(taps-1) across 4 taps when B > 0.25 px and the strip is moving, otherwise 1 tap. Conversion back to pixels uses each clip center and the same rotation.
6. Coverage: a sample is valid when inside the clip frame [0,W-1]x[0,H-1] and (inside the crop rectangle or Wrap != No). Tile maps crop coordinates with mod; Reflect mirrors with period 2*crop size.
7. Opacity/compositing per tap: top clip = source for Slide Off, to for Slide On / Side by Side. Normal unpremultiplies straight RGBA, lays top over base (outRGB = topStraight*topA + baseStraight*baseA*(1-topA), outA = topA + baseA*(1-topA)) and outputs premultiplied RGB. As Premult applies topStoredRGB + baseStoredRGB*(1-topA). All Opaque picks stored top RGB when covered, else stored base RGB, and outputs alpha 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 0.5 | 0..1 | Transition ratio 0..1. Effective 0 returns source exactly; effective 1 returns to exactly. Wipe On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg transitions from source to to; Wipe On from Bg reverses (effective progress = 1 - Amount). |
| auto_trans | bool | false | bool | Off: drive progress with Amount. On: compute progress automatically as frame/(duration*fps-1), clamped 0..1. |
| style | enum | "Slide Off" | Slide Off, Slide On, Side by Side | Which clip slides. Slide Off: outgoing source strips slide off to reveal stationary to. Slide On: incoming to strips slide on over stationary source. Side by Side: source slides off while to slides on next to it. |
| motion_blur | float | 0.3 | 0..20 | Scales the trailing shutter length up to 0.8 x span with up to 4 equal-weight nearest taps. 0 disables multi-tap blur. |
| strip_size | float | 0.1 | 0.01..1 | Nominal strip width as a fraction of the frame height reference span; 0.1 gives about ten strips. Changing it changes layout and timing, so keep it static while animating Amount. |
| randomize_size | float | 0 | 0..1 | Jitters each strip boundary by up to +/-0.42 x strip_size using a repeatable hash of strip index and Seed. 0 gives uniform strips. |
| strip_angle | float | 0 | -360..360 | Angle in degrees at which strips are divided and slide along. 0 = horizontal bands sliding along +X; 90 = vertical bands sliding along +Y. |
| strip_shift | float | 0 | -100..100 | Shifts strip boundaries along the across-strip axis in strip widths. Keep static while animating Amount. |
| speed | float | 10 | 1..1000 | Per-strip speed and stagger. Clean-room timing: each strip slides for duration = 1/(1+0.12*Speed) of the timeline; high values give short separated slides, low values overlap many strips in a ripple. |
| slow_start | float | 1 | 0..1 | Per-strip acceleration easing: 0 starts at full speed (linear); 1 blends to quadratic slow-start acceleration. |
| order | enum | "Top Down" | Top Down, Bottom Up, Random, Center Out, Edges In | Order strips leave: Top Down, Bottom Up, Random (hashed with Seed), Center Out alternating outward, or Edges In alternating inward. |
| seed | float | 0.123 | 0..1000 | Seed for repeatable randomized strip sizes and Random order. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores alpha and outputs alpha 1 (gaps black); Normal composites straight RGBA then premultiplies; As Premult composites stored premultiplied RGBA directly. |
| crop_top | float | 0 | 0..8192 | Removes this many pixels from the top of both input regions (clamped to 49% of each clip axis). Wrap fills exposed borders. |
| crop_bottom | float | 0 | 0..8192 | Removes this many pixels from the bottom of both input regions (clamped to 49% of each clip axis). |
| crop_left | float | 0 | 0..8192 | Removes this many pixels from the left of both input regions (clamped to 49% of each clip axis). |
| crop_right | float | 0 | 0..8192 | Removes this many pixels from the right of both input regions (clamped to 49% of each clip axis). |
| wrap | enum | "No" | No, Tile, Reflect | How borders exposed by cropping are filled inside each clip frame: No = transparent, Tile = repeated crop, Reflect = mirrored crop. Pixels outside the original clip frame never wrap. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | image | yes | Outgoing / foreground clip; starts the transition at progress 0. |
| to | image | yes | Incoming / background clip supplied with `--effect-input to=<png>`; ends the transition at progress 1. |

## Presets

| Preset | Parameters | Description |
| --- | --- | --- |
| classic_slide_off | `{"amount":0.5,"style":"Slide Off","motion_blur":0.3,"strip_size":0.1,"speed":10,"slow_start":1,"order":"Top Down"}` | Documented defaults at 50%: Slide Off, strip size 0.1, speed 10, slow start 1, motion blur 0.3, Top Down. |
| smooth_wave | `{"amount":0.5,"style":"Slide Off","motion_blur":0.9,"strip_size":0.08,"randomize_size":0.1,"speed":2,"slow_start":0.85}` | Low speed with many overlapping strips in a smooth ripple and extra motion blur. |
| slide_on_fast | `{"amount":0.5,"style":"Slide On","motion_blur":0.12,"strip_size":0.12,"speed":28,"slow_start":0.5}` | Incoming strips slide on quickly over the outgoing clip with minimal blur. |
| side_by_side_half | `{"amount":0.5,"style":"Side by Side","motion_blur":0.4,"strip_size":0.1,"speed":10,"slow_start":0.8}` | Outgoing and incoming strips slide next to each other at the midpoint. |
| center_burst | `{"amount":0.45,"style":"Slide Off","motion_blur":0.5,"strip_size":0.09,"randomize_size":0.35,"strip_angle":18,"speed":14,"slow_start":0.9,"order":"Center Out","seed":2.4}` | Center Out order with tilted strips, randomized widths and strong slow start. |
| random_shuffle | `{"amount":0.5,"style":"Slide Off","motion_blur":0.4,"strip_size":0.11,"randomize_size":0.65,"strip_angle":-22,"speed":12,"slow_start":0.8,"order":"Random","seed":4.2}` | Random order with strongly varied strip sizes and a reverse tilt. |
| edges_in_vertical | `{"amount":0.5,"style":"Slide Off","motion_blur":0.3,"strip_size":0.08,"randomize_size":0.15,"strip_angle":90,"speed":12,"slow_start":1,"order":"Edges In","seed":1.3}` | Vertical strips closing in from both edges with Bottom Up/Edges In order. |
| reverse_wave_crop | `{"amount":0.25,"transition_dir":"Wipe On from Bg","style":"Slide Off","motion_blur":0.5,"strip_size":0.1,"speed":6,"slow_start":0.8,"order":"Bottom Up","crop_top":100,"crop_bottom":100,"crop_left":100,"crop_right":100,"wrap":"Tile"}` | Reverse direction (Wipe On from Bg) at Amount 0.25 with tiled 100 px crop borders and slow wave timing. |

## Clean-room approximations and fuel

- Sapphire documents controls, modes and defaults but not internal formulas. Strip layout, timing curve, span, 4-tap shutter kernel, crop-domain wrap and compositing equations are clean-room NinoCut choices.
- The documented Crop controls have a default of 0 and range 0 or greater; NinoCut bounds them to 8192 px and clamps each side to 49% of the clip axis, and exposes Wrap as No/Tile/Reflect.
- Strip Shift, Speed and Speed-related bounds are bounded (-100..100 strips, 1..1000, Slow Start 0..1) whereas the vendor lists some as any. All sampling uses nearest lookup (filter 0) only.
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed.

- **Fuel / limits:** Single pass, no buffers/state, nearest input sampling only. At most 4 motion-blur taps; each tap reads at most 4 channels of source + 4 channels of to = 32 nearest reads per pixel (20 in Slide Off/Slide On when both clips share the loop, 32 for Side by Side), no other loops. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); there is no manifest fuel override.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
