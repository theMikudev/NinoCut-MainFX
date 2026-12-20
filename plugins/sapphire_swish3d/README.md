# Swish3D

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_swish3d` — a single-shader remake of the documented Boris FX Sapphire 2027 **Swish3D** transition (S_Swish3D, category Other Transitions), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_swish3d`
- Output: `rgba8`, dimensions `same` (premultiplied RGBA channels)
- Inputs: implicit `source` (outgoing/current layer) and required image input `to` (`--effect-input to=<image>`; incoming/background layer)
- Presets: 8; parameters: 26

## Behavior

- **Progress** runs 0..1. Effective progress <= 0.000001 returns source RGBA unchanged; >= 0.999999 returns `to` RGBA unchanged (nearest at the same pixel). **Wipe On from Bg** reverses; **Auto Trans** uses frame/(duration*fps - 1) and stays 0 for single-frame renders.
- **Shaping**: Slow In / Slow Out build a monotone cubic Hermite curve e(p) from 0 to 1. Motion uses envelope env = sin(pi*e), rising to 1 at e = 0.5 and returning to 0 at e = 1, so both clips return to identity at the exact endpoints. From movement amount uf = env*Rel Amp From; To amount ut = env*Rel Amp To applied to the opposite target (default -1 means opposite motion; positive means same direction as From; 0 stops To).
- **From transform** (uf): Z distance z = Z Dist^uf; uniform/relative scale = Scale^uf * Scale Rel^uf; rotation Rotate*uf degrees; swivel/tilt angles Swivel*uf and Tilt*uf; shift Shift*uf frame fractions; shear Shear*uf. **To** uses the same formulas with ut.
- **Inverse perspective**: output pixels are mapped through inverse 2D rotation, shift, 2x2 inverse shear, 3D camera-ray inverse perspective for swivel/tilt, then anisotropic zoom division. Camera distance is 2/Perspective Amount so larger values strengthen perspective.
- **Blur Warp** takes three temporal taps of the shaped transition at progress offsets (-0.5, 0, +0.5)*Motion Blur*0.02 with weights 0.25/0.5/0.25 when Motion Blur > 0 (otherwise one tap). **Chroma Warp** takes one tap and offsets red sampling outward and blue inward along the radial direction from Center by Motion Blur*0.02*min(W,H)*env pixels, keeping green/alpha centered.
- **Fade**: Fade Mid Time m sets e_mid. For 0 < m < 1 the fade weight is fm = clamp(e,0,1)^(log(0.5)/log(m)), so fm = 0.5 at e = m; m = 0 gives fm = 1; m = 1 gives fm = 0 (From remains opaque until the exact 1 early-out). From and To: out = From*(1-fm) + To*fm. Only From: From fades out over opaque To. Only To: To fades in over opaque From.
- **Wrap From/To**: No leaves out-of-frame samples transparent/black; Tile repeats; Reflect mirror-wraps. Brightness scales RGB; Mid Brightness interpolates 1 to Mid Brightness and back to 1 by env; Opacity selects All Opaque, Normal or As Premult.

## Clean-room math

1. Hermite time curve: e = clamp((p^3 - 2p^2 + p)*(1-SlowIn) + (-2p^3 + 3p^2) + (p^3 - p^2)*(1-SlowOut), 0, 1). This reduces to p when SlowIn = SlowOut = 0 and to smoothstep when both are 1. Envelope env = clamp(sin(pi*e), 0, 1).
2. Pivot P = ((W-1)/2 + Center.x*W, (H-1)/2 + Center.y*H). For each clip, dx = x - Px, dy = y - Py. Inverse 2D rotation: rx = dx cos(rot) + dy sin(rot), ry = -dx sin(rot) + dy cos(rot). Subtract shift: sx = rx - Shift.x*W*a, sy = ry - Shift.y*H*a. Inverse shear (shx = Shear.x*a, shy = Shear.y*a): det = 1 - shx*shy (clamped in sign to |det| >= 0.05); ux = (sx - shx*sy)/det, uy = (sy - shy*sx)/det.
3. 3D perspective: let b = radians(Swivel*a), t = radians(Tilt*a), cb/sb/ca/sa their cos/sin. Matrix R = Rx(t)*Ry(b) has R-transpose row3 coefficients a1 = sb, a2 = -sa*cb, a3 = ca*cb. Camera distance D = 2/Perspective Amount. Ray inverse: den = a3*D - a1*ux - a2*uy (|den| >= 0.001); k = a3*D/den; projected point Pp = (ux*k, uy*k, D*(1-k)). Source plane: X = cb*Pp.x + sb*(sa*Pp.y - ca*Pp.z), Y = ca*Pp.y + sa*Pp.z.
4. Zoom and final sample: z = Z Dist^a, sc = Scale^a, rlx = Scale Rel.x^a, rly = Scale Rel.y^a, zoomX = max(0.02, sc*rlx/z), zoomY = max(0.02, sc*rly/z); q = (Px + X/zoomX, Py + Y/zoomY). With no rotation/swivel/tilt/shift/shear and Scale 1, this reduces to P + (screen-P)/zoom, so Z Dist < 1 enlarges From and Z Dist > 1 enlarges the sampling spread (shrinks the image).
5. Opacity conversion: All Opaque treats covered samples as opaque stored RGB with alpha = coverage; Normal unpremultiplies straight RGBA; As Premult uses stored values directly. Fade rules are evaluated on these premultiplied RGBA representations. After averaging the 3 taps, RGB is scaled by Brightness*mix(1, Mid Brightness, env0); All Opaque outputs alpha 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0.5 | 0..1 | Transition ratio 0..1. Effective 0 returns source exactly; effective 1 returns to exactly. Wipe On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Wipe Off to Bg" | Wipe Off to Bg, Wipe On from Bg | Wipe Off to Bg transitions from source to to; Wipe On from Bg computes 1 - Progress. |
| auto_trans | bool | false | bool | Off: drive the transition with Progress. On: compute progress automatically as frame/(duration*fps-1), clamped 0..1. |
| mode | enum | "Blur Warp" | Blur Warp, Chroma Warp | Blur Warp: 3-tap temporal warp motion blur when Motion Blur > 0. Chroma Warp: single-tap radial RGB channel separation proportional to Motion Blur, producing color fringing. |
| center | vec2 | [0,0] | vec2 | 3D transform pivot as [x,y] offsets from the frame center in frame widths/heights. Components clamp to -4..4. |
| motion_blur | float | 1 | 0..8 | Blur Warp: scales the 3-tap temporal sample spacing (up to +/-0.08 in progress at 8); 0 disables blur. Chroma Warp: scales radial RGB channel displacement to +/-0.16*min(W,H) at 8. |
| z_dist | float | 0.5 | 0.001..16 | Target zoom distance for From: values below 1 enlarge From (sampling coordinate divided by z^env); values above 1 shrink it. To receives the opposite movement (z^(-env) by default). |
| rotate | float | 0 | -1440..1440 | 2D rotation for From, scaled by envelope and Rel Amp From; To receives the opposite rotation by default. |
| swivel | float | 0 | -720..720 | 3D rotation left/right about the vertical axis for From; To rotates oppositely by default. |
| tilt | float | 0 | -720..720 | 3D rotation up/down about the horizontal axis for From; To rotates oppositely by default. |
| perspective_amount | float | 1 | 0.25..4 | Lens telescoping strength for Swivel/Tilt. Camera distance = 2/Perspective Amount: larger values give stronger perspective (range .25..4). |
| shift | vec2 | [0,0] | vec2 | Translation as [x,y] fractions of frame width/height for From; To receives the opposite translation. Components clamp to -8..8. |
| scale | float | 1 | 0..2 | Uniform scale target for From (multiplicative power by movement amount); To receives the opposite power by default. 1 leaves scale unchanged. |
| scale_rel | vec2 | [1,1] | vec2 | Relative horizontal/vertical scale target for From; To receives the opposite power. Components clamp to 0..2 (minimum 0.0001 in the shader). |
| shear | vec2 | [0,0] | vec2 | Horizontal/vertical shear target for From, with exact inverse-shear sampling; To receives the opposite shear. Components clamp to -4..4. |
| rel_amp_from | float | 1 | -8..8 | Scales all movement applied to From. 0 disables moving From; negative reverses its motion. |
| rel_amp_to | float | -1 | -8..8 | Scales movement applied to To relative to From. Default -1 moves To in the opposite direction; 0 disables To motion; positive values move To in the same direction as From. |
| fade | enum | "From and To" | From and To, Only From, Only To | From and To: crossfades both clips. Only From: fades From out over opaque To so To remains where From does not cover. Only To: fades To in over opaque From. |
| fade_mid_time | float | 0.5 | 0..1 | Shaped-time midpoint of the dissolve. The fade weight is e^k with k = log(0.5)/log(Fade Mid Time), so weight = 0.5 exactly at e = Fade Mid Time. 1 keeps From fully opaque for the whole transition (until the exact 1 early-out); 0 shows To immediately. |
| slow_in | float | 0.5 | 0..1 | Blends the monotone time-shaping Hermite curve toward zero start slope (0 = linear-ish, 1 = smooth start). |
| slow_out | float | 0.5 | 0..1 | Blends the monotone time-shaping Hermite curve toward zero end slope (0 = linear-ish, 1 = smooth deceleration). |
| wrap_from | enum | "Reflect" | No, Tile, Reflect | Outside-bounds sampling for source (both axes in this clean-room implementation): No = transparent/black, Tile = repeat, Reflect = mirrored repeat. |
| wrap_to | enum | "Reflect" | No, Tile, Reflect | Outside-bounds sampling for to (both axes): No = transparent/black, Tile = repeat, Reflect = mirrored repeat. |
| brightness | float | 1 | 0..8 | Scales RGB of the result. Keep 1 at endpoints for pop-free transitions. |
| mid_brightness | float | 1 | 0..8 | Target RGB scale at the middle of the transition, ramped by mix(1, Mid Brightness, sin(pi*e)) and back to 1 at the end. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque ignores input alpha and outputs alpha 1; Normal composites straight RGBA then premultiplies; As Premult composites stored premultiplied RGBA directly. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | image | yes | Outgoing / foreground clip; starts the transition at progress 0. |
| to | image | yes | Incoming / background clip supplied with `--effect-input to=<png>`; ends the transition at progress 1. |

## Presets

| Preset | Parameters | Description |
| --- | --- | --- |
| classic_swish | `{"progress":0.5,"z_dist":0.5,"motion_blur":1,"rel_amp_from":1,"rel_amp_to":-1,"fade":"From and To"}` | Documented defaults at 50%: Z Dist 0.5, Motion Blur 1, Blur Warp, Rel Amp From 1 / To -1, From and To fade. |
| quarter_push | `{"progress":0.25,"z_dist":0.75,"swivel":20,"tilt":8,"perspective_amount":1.2,"mid_brightness":1.08}` | 25% into a gentle perspective push with 20-degree swivel and slight tilt. |
| dramatic_swivel | `{"progress":0.5,"z_dist":0.4,"swivel":55,"tilt":16,"perspective_amount":1.6,"rotate":-8,"motion_blur":1.5}` | Mid-transition strong 3D swivel with tilt, deeper Z Dist and 1.6 perspective. |
| tilt_and_shear | `{"progress":0.5,"z_dist":0.6,"tilt":35,"swivel":12,"shear":[0.25,-0.15],"shift":[1.2,0.4],"scale":1.15,"rotate":14}` | Tilt 35 degrees with diagonal shear, horizontal shift, 1.15 scale and rotation. |
| chroma_fringe | `{"progress":0.5,"mode":"Chroma Warp","motion_blur":2.5,"swivel":28,"tilt":6,"z_dist":0.55}` | Chroma Warp mode at Motion Blur 2.5 with a 28-degree swivel for radial RGB fringing. |
| only_to_reveal | `{"progress":0.5,"fade":"Only To","fade_mid_time":0.35,"z_dist":0.7,"swivel":18,"scale":1.12,"wrap_from":"Reflect","wrap_to":"Reflect"}` | Only To fade with early Fade Mid Time 0.35, From scaling and swiveling while To fades in over it. |
| only_from_over | `{"progress":0.55,"fade":"Only From","fade_mid_time":0.65,"z_dist":1.4,"rotate":25,"scale":0.85,"shift":[0.8,-0.5]}` | Only From fade at Fade Mid Time 0.65: From rotates 25 degrees and shrinks over opaque To. |
| reverse_shrink | `{"progress":0.25,"transition_dir":"Wipe On from Bg","z_dist":1.2,"scale":0.8,"rotate":-18,"wrap_from":"Tile","wrap_to":"Tile"}` | Reverse direction at Progress 0.25 (75% effective), Z Dist 1.2, scale 0.8, rotation -18 degrees and tiled wraps. |

## Clean-room approximations and fuel

- Sapphire documents controls and defaults but not internal formulas. The Hermite Slow In/Out curve, sin(pi*e) envelope, perspective camera model and camera distance 2/Perspective Amount, power-based scale/Z Dist composition, power-law Fade Mid Time mapping, 3-tap temporal spacing and radial Chroma Warp offset are clean-room NinoCut choices.
- The documented Wrap From/To are per-axis X/Y popups; this clean-room implementation exposes one enum per clip applying to both axes. The documented Filter checkbox (adaptive resampling), Steps/Color1-3/White Balance spectrum controls and on-screen widget toggles (Show To/From Shift/Transform/Center) are omitted; all sampling is nearest (filter 0).
- The documented Relative Amp, Rotate, Swivel, Tilt, Shift and Shear ranges are "any"; NinoCut bounds them (Rel Amp -8..8, Rotate -1440..1440, Swivel/Tilt -720..720, Shift components -8..8, Shear components -4..4). Scale Rel components clamp to 0.0001..2, Z Dist 0.001..16, Perspective .25..4, Fade Mid Time 0..1.
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed.

- **Fuel / limits:** Single pass, no buffers/state, nearest input sampling only. Blur Warp uses 1 or 3 temporal taps; each tap performs the perspective/affine math twice (From and To) and reads at most 4 channels per clip = 8 reads, so at most 24 nearest reads per pixel. Chroma Warp uses one tap and at most 6 channel reads per pixel (green/alpha shared, red/blue offset). No unbounded loops. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); there is no manifest fuel override.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
