# WhipLash

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_whiplash` — a single-shader remake of the documented Boris FX Sapphire 2027 **WhipLash** transition (S_WhipLash, category Other Transitions), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_whiplash`
- Output: `rgba8`, dimensions `same` (premultiplied RGBA channels)
- Inputs: implicit `source` (outgoing/current layer) and required image input `to` (`--effect-input to=<image>`; incoming/background layer)
- Presets: 8; parameters: 25

## Behavior

- **Progress** runs 0..1. Effective progress <= 0.000001 returns source RGBA unchanged; >= 0.999999 returns `to` RGBA unchanged (nearest at the same pixel). **Wipe On from Bg** reverses the ratio; **Auto Trans** uses frame/(duration*fps - 1) and stays 0 when duration*fps <= 1.
- **Whip motion**: From starts at identity and moves by Shift*0.125 frame, rotates by Rotate and scales from 1 toward Scale as envelope e(p) rises 0..1; To starts with the opposite offset and deviation (-Shift*(1-e), -Rotate*(1-e), 2-Scale at e=0) and settles to identity. From is layered over To in the overlap; uncovered areas are transparent/black depending on Edge Mode.
- **Whip Out**: Smooth uses smoothstep(p). Bounce adds 0.18*exp(-4*(1-p))*sin(10*(1-p))*(1-(1-p)^4) to the envelope, bouncing around 1 before settling. Snap adds 0.20*smoothstep(0.12,0.55,p)*(1-smoothstep(0.92,1,p)), holding an overshoot then snapping back to 1 over the final 8%.
- **Blur / RGB lash**: With Mix RGB = 0 and Motion Blur > 0, each clip gets a 3-tap (0.25, 0.5, 0.25) nearest blur along its travel direction, length Motion Blur*0.02*min(W,H). With Mix RGB > 0, each channel takes three weighted nearest taps along Angle: tap fraction f = 0, 0.5, 1; weight = mix(1-f, f, Bias)/1.5; per-channel offset = shift + width*(f-0.5) where shift = (Shift RGB + Shift Channel)*0.012*min(W,H)*Motion Blur and width = Blur Amount*Blur Channel*0.012*min(W,H)*Motion Blur. Final channel = mix(sharp, blurred, Mix RGB).
- **Edge Mode**: Transparent makes out-of-frame samples uncovered; Repeat wraps with mod; Reflect mirror-wraps. **Soft Borders** multiplies the output RGB and alpha by a smoothstep over the outer 2.5% of min(W,H) in Normal/As Premult modes (not in All Opaque). **Brightness** scales RGB and **Offset Darks** adds a gray offset before final clamp.

## Clean-room math

1. Envelope: q = p*p*(3-2p). Smooth: e = q. Bounce: e = clamp(q + 0.18*exp(-4*(1-p))*sin(10*(1-p))*(1-(1-p)^4), 0, 1.3). Snap: e = clamp(q + 0.20*smoothstep(0.12,0.55,p)*(1-smoothstep(0.92,1,p)), 0, 1.3). All give e(0)=0 and e(1)=1.
2. Pivot = frame center + Center*[W,H]. From offset = Shift*0.125*[W,H]*e; From rotation = radians(Rotate*e); From zoom = max(0.02, mix(1,Scale,e)). Inverse affine sample: dx = (x - offsetX) - pivotX, dy = (y - offsetY) - pivotY; q = pivot + ((dx cos + dy sin), (-dx sin + dy cos))/zoom.
3. To uses eT = 1 - e: offset = -Shift*0.125*[W,H]*eT; rotation = radians(-Rotate*eT); zoom = max(0.02, 1 - (Scale-1)*eT). The same inverse affine mapping is applied with To frame size.
4. Lash-offset samples reuse the affine inverse linearly: adding screen delta (ddx,ddy) changes (qx,qy) by ((ddx cos + ddy sin)/zoom, (-ddx sin + ddy cos)/zoom). For the pure motion-blur path, travel direction = normalize(Shift*[W,H]) (fallback Angle direction if Shift is zero); From taps use +direction and To taps -direction over offsets (k-1)*0.5*length for k=0,1,2.
5. Wrap: mode Transparent clamps coordinates but marks out-of-frame samples uncovered; mode Repeat uses mod(c,size); mode Reflect mirrors with period 2*(size-1). Coverage is 1 when in frame or mode > 0.5.
6. Opacity: All Opaque selects From stored RGB when From is covered, else To stored RGB, with alpha 1. Normal unpremultiplies both clips, lays From over To (outRGB = FromStraight*Fa + ToStraight*Ta*(1-Fa), outA = Fa + Ta*(1-Fa)) and outputs premultiplied RGB. As Premult applies FromPM + ToPM*(1-Fa). Normal/As Premult then multiply by Soft Borders feather; final RGB = clamp(RGB*Brightness + Offset Darks, 0, 1).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0.5 | 0..1 | Transition ratio 0..1. Effective 0 returns source exactly; effective 1 returns to exactly. Wipe On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg transitions from source to to; Wipe On from Bg computes 1 - Progress. |
| auto_trans | bool | false | bool | Off: drive the wipe with Progress. On: compute progress automatically as frame/(duration*fps-1), clamped 0..1. |
| center | vec2 | [0,0] | vec2 | Pivot for rotation and scaling as [x,y] offsets from the frame center in frame widths/heights. Components are clamped to -4..4. |
| motion_blur | float | 1 | 0..8 | Scales blur length. With Mix RGB 0 it drives a 3-tap symmetric nearest blur along each clip travel direction; with Mix RGB > 0 it scales the RGB split/blur shifts and widths. |
| rotate | float | 0 | -1440..1440 | From rotates by Rotate*envelope; To starts at -Rotate and unwinds to 0 as the transition completes. |
| shift | vec2 | [-4,0] | vec2 | Translation in 1/8 frame widths (x) and 1/8 frame heights (y); default [-4,0] = half a frame left. From moves by Shift*envelope, To starts at -Shift*(1-envelope). Components clamp to -8..8. |
| scale | float | 1 | 0..2 | From scales from 1 toward Scale over the transition; To starts at the opposite deviation 2-Scale and settles to 1. |
| whip_out | enum | "Smooth" | Smooth, Bounce, Snap | End-of-transition motion profile. Smooth: smoothstep deceleration. Bounce: damped oscillating overshoot settling to 1. Snap: late overshoot held then rapidly snapped back to 1 over the last 8%. |
| mix_rgb | float | 0 | 0..1 | Blends from sharp samples (0) to per-channel RGB shift/blur along Angle (1). 0 disables RGB lash processing. |
| blur_amount | float | 1.25 | 0..8 | Scales the RGB blur width along Angle relative to Blur Red/Green/Blue and Motion Blur. |
| angle | float | 0 | -360..360 | Direction of the RGB lash blur/split path in degrees; 0 = horizontal +X. |
| shift_rgb | float | 2 | -8..8 | Base RGB shift along Angle; a negative value shifts in the opposite direction. Channel shifts add Shift Red/Green/Blue. |
| bias | float | 0.5 | 0..1 | Weights three blur taps along the path. 0.5 = equal thirds; 0 weights the trailing (-Angle) side most (weights 2/3,1/3,0); 1 weights the +Angle side most (0,1/3,2/3). |
| blur_red | float | 1 | 0..4 | Red blur width relative to Blur Amount * Motion Blur. |
| blur_green | float | 0.5 | 0..4 | Green blur width relative to Blur Amount * Motion Blur. |
| blur_blue | float | 0 | 0..4 | Blue blur width relative to Blur Amount * Motion Blur. 0 keeps blue taps at the shifted point. |
| shift_red | float | 0.5 | -8..8 | Additional red channel shift along Angle added to Shift RGB. |
| shift_green | float | 0.25 | -8..8 | Additional green channel shift along Angle added to Shift RGB. |
| shift_blue | float | 0 | -8..8 | Additional blue channel shift along Angle added to Shift RGB. |
| brightness | float | 1 | 0..4 | Scales RGB after compositing. Keep 1 at the endpoints for pop-free transitions. |
| offset_darks | float | 0 | -2..2 | Adds this gray value to RGB (negative deepens darks, positive lifts them). |
| edge_mode | enum | "Reflect" | Transparent, Repeat, Reflect | Sampling outside each clip frame: Transparent = uncovered (transparent/black), Repeat = wrap, Reflect = mirrored wrap. |
| soft_borders | bool | false | bool | Feathers the outer 2.5% of the output frame into transparency in Normal and As Premult modes, mimicking soft transparent borders around the transformed clips. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1; Normal composites straight RGBA then premultiplies; As Premult composites stored premultiplied RGBA directly. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | image | yes | Outgoing / foreground clip; starts the transition at progress 0. |
| to | image | yes | Incoming / background clip supplied with `--effect-input to=<png>`; ends the transition at progress 1. |

## Presets

| Preset | Parameters | Description |
| --- | --- | --- |
| classic_whip | `{"progress":0.5,"shift":[-4,0],"whip_out":"Smooth","motion_blur":1,"mix_rgb":0}` | Documented defaults at 50%: Shift [-4,0] (= half-frame), Smooth whip-out, Motion Blur 1, no RGB mix. |
| quarter_smooth | `{"progress":0.25,"rotate":12,"scale":1.12,"whip_out":"Smooth"}` | 25% into a smooth horizontal whip with scale-up and rotation. |
| three_quarter_bounce | `{"progress":0.75,"whip_out":"Bounce","scale":1.15,"rotate":18,"brightness":1.05}` | 75% through with Bounce overshoot, brighter grade and 1.15 scale. |
| snap_whip | `{"progress":0.7,"whip_out":"Snap","rotate":30,"scale":1.2,"mix_rgb":1,"angle":12,"blur_amount":1.6}` | Late overshoot Snap profile with a stronger 30-degree rotation and RGB lash fully mixed. |
| rgb_lash_split | `{"progress":0.5,"mix_rgb":1,"angle":0,"motion_blur":1.5,"blur_amount":1.8,"shift_rgb":3,"bias":0.7,"blur_red":1.2,"blur_green":0.6,"blur_blue":0}` | Mid-transition RGB lash split at Mix RGB 1: strong red/green shift, blue sharp, Bias 0.7, horizontal Angle 0. |
| rgb_lash_diagonal | `{"progress":0.55,"mix_rgb":0.85,"angle":28,"motion_blur":1.2,"blur_amount":2,"bias":0.25,"shift_rgb":2.5,"rotate":-10}` | Diagonal 28-degree RGB streak lash with negative Bias weighting and tilted shift. |
| vertical_whip | `{"progress":0.5,"shift":[0,-4],"scale":1.1,"rotate":0,"edge_mode":"Reflect"}` | Vertical downward whip (Shift [0,-4]) with 1.1 scale and Reflect edges. |
| soft_center_pivot | `{"progress":0.5,"center":[0.25,0],"scale":1.25,"soft_borders":true,"edge_mode":"Transparent","offset_darks":0.05}` | Pivot shifted 25% right, scale 1.25, Soft Borders on, Transparent edges and +0.05 lifted darks. |

## Clean-room approximations and fuel

- Sapphire documents controls and defaults but not internal formulas. The Whip Out envelopes, mapping of Shift to 1/8-frame units (so the documented default [-4,0] equals half a frame), RGB lash blur/shift pixel scales, 3-tap kernels, Bias weights and Soft Borders feather are clean-room NinoCut choices.
- The documented Shift, Rotate, Blur Amount and per-channel bounds are "any"/"0 or greater"; NinoCut bounds them (Shift -8..8, Rotate -1440..1440 deg, Blur Amount 0..8, Shift RGB/channels -8..8, channel blurs 0..4, Brightness 0..4, Offset Darks -2..2) for predictable rendering.
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed. All sampling uses nearest lookup (filter 0) only.

- **Fuel / limits:** Single pass, no buffers/state, nearest input sampling only. Sharp path reads 4 channels of each clip (8 reads). RGB lash path adds 3 taps x 3 channels x 2 clips = 18 reads (26 total). Pure motion-blur path uses 3 taps x 4 channels x 2 clips = 24 reads. At most 26 nearest reads per pixel, no other loops beyond the bounded 3-tap kernels. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); there is no manifest fuel override.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
