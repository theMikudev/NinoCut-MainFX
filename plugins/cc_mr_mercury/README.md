# CC Mr. Mercury

NinoCut MainFX plugin `com.themikudev.mainfx.cc_mr_mercury` (catalog `fx-native-cc-mr-mercury`).
Native After Effects reference: After Effects 27.0.1 -> Simulation -> CC Mr. Mercury (CycoreFX HD 1.8.9). Clean-room implementation from public CycoreFX HD 1.8.9 manual and Adobe documentation only; no vendor code or assets were used. Formulas, units and numeric defaults below are clean-room choices because the public sources document behavior and ranges but not the internal algorithm or most default values.

## What it does
Mr. Mercury is a stateful particle system that emits liquid blobs from an elliptical producer, pushes them through one of 12 animation models (Explosive, Fractal Explosive, Twirl, Twirly, Vortex, Fire, Direction, Direction Normalized, Bi-Directional, Bi-Directional Normalized, Jet, Jet Sideways) and draws them as smoothly merging, lit liquid-metal blobs. The source layer is used only as a reflection map; the output is premultiplied RGBA8 blobs on a transparent background.

## Persistent state (SDK 1.7.0 `state` arrays, 5184 bytes)
The manifest declares `effect.state_bytes = 5184` = 4 x 1296 floats:

| Array | Size | Contents |
| --- | --- | --- |
| `hdr` | 16 | [0] initialized, [1] active count, [2] last time, [3] emission accumulator, [4] emission sequence, [5..6] last producer, [7] last aspect |
| `s_px`, `s_py` | 128 each | blob centre (layer-height units, X = 0..aspect, Y = 0..1 down) |
| `s_vx`, `s_vy` | 128 each | velocity (height units / s) |
| `s_age`, `s_life` | 128 each | age and total lifetime (s) |
| `s_sz` | 128 | per-blob size jitter 0.78..1.22 |
| `s_ph`, `s_w` | 128 each | `s_ph`: oscillation phase (Fire); `s_w`: swirl sense (Twirl/Twirly) or oscillation frequency (Fire) |
| `s_rad` | 128 | cached draw radius for the current frame (Influence Map + birth/death size applied once per frame) |

Layout: 10 state arrays of 128 floats + `hdr[16]` = 1296 floats (well inside the 32-array / 4096-per-array / 65536-float limits).
The simulation advances **once per frame at pixel (0,0)**; all other pixels only read the state. The pool is compact (swap-remove of dead blobs), so the per-pixel render loop runs over live blobs only and is capped at 128.

### Time stepping
- Host zero-initializes state. On the first call, or when the frame time jumps backwards or by more than 1.5 s, the plugin resets the pool and runs a deterministic pre-roll of `min(Longevity, 6) s` in `clamp(round(14 * pre), 8, 84)` equal substeps so frame 0 and random-access frames already show a steady-state stream of blobs.
- Sequential frames: `dt = time - last_time`; `dt <= 0` does not advance; otherwise `n = clamp(ceil(dt / 0.03333), 1, 45)`, substep `dt / n` (so up to 1.5 s jumps are integrated smoothly, including 1 fps sequences). Each substep integrates live blobs, compacts dead ones and then emits.
- Producer velocity (Jet / Jet Sideways) is a finite difference of the Producer parameter over the call (0 during pre-roll), clamped to +/-4 heights/s.

### Emission
Per substep `emit_acc += Birth Rate * dt`; while `emit_acc >= 1` and active < 128 one blob is emitted and the accumulator drops by 1 (clamped to 1 when the pool is full). Deterministic uniforms `u1..u8 = hash2(seq * a + b, c)` use a persistent sequence counter. Position inside the ellipse: `bx = Producer.x * aspect + RadiusX * aspect * sqrt(u1) * cos(2*pi*u2)`, `by = Producer.y + RadiusY * sqrt(u1) * sin(2*pi*u2)`. Lifetime `Longevity * (0.92 + 0.16*u3)`; size jitter `0.78 + 0.44*u4`.

### Forces and animation models
Angles use degrees, 0 = right (+X), positive clockwise on screen (+Y is down). `s = |Velocity| / 100` heights/s; negative Velocity reverses directional emission.
- All modes except Fire/Vortex: gravity accelerates +Y by `Gravity/100`. Fire: `ay = -1.15 * Gravity/100` (positive Gravity makes blobs rise) and `ax += Extra/100 * 1.9 * freq * cos(phase + freq*age)`, `freq = 4.5..10 rad/s`. Vortex: velocity relaxes toward an orbital target around Producer, `a += 2.2 * (v_target - v) - d * (0.35 + 0.9*Gravity/100)` with `v_target = 1.5 * omega * (-dy, dx)` and `omega = (Direction/180) * 1.7 * exp(-0.006 * Extra * age)`; positive Gravity narrows the funnel through the inward pull and lifts it with `ay -= 1.25 * Gravity/100 + 0.08`. Twirl/Twirly add curl `(-dy, dx)/r * sense * (0.35 + s) * 2.6 * exp(-(0.15 + 0.035*Extra) * age)` around Producer.
- Emission velocity: Explosive random angle, speed `s*(0.45+0.9*u6)` (Extra unused). Fractal Explosive angle `rad(Direction) + (fbm2(u6*3.17+1.3, seq*0.371+0.7, 4.2, 3)-0.5)*4.6 + (u7-0.5)*0.5`, speed `s*(0.35+0.95*fract(f*3.3+u7))` (not interpolated across Direction changes). Twirl/Twirly tangential angle `rad(Direction)+u6*2pi+pi/2` with sense +1 (Twirl) or random +/-1 (Twirly). Vortex tangential with speed `s*(0.3+0.45*u6)`. Fire initial upward speed `(0.55+0.55*u7)*s` with horizontal jitter and Direction bias. Direction / Normalized: cone `rad(Direction) + (2u6-1)*rad(Extra)`, speed varied `s*(0.35+0.95*u7)` or equal `s`. Bi-Directional / Normalized: the same cone plus 0 or pi. Jet: producer velocity + Direction bias `0.45*s` + random `(0.3+0.03*Extra)*s`. Jet Sideways: producer velocity rotated 90 degrees + Direction bias + random `0.35*s`.
- Blob Influence: for each blob, every strictly larger blob (size jitter > own + 0.015) adds acceleration `(dx,dy) * min(55, (Blob Influence/100 * 1.25) * (sz_j - sz_i) / (d^2 + 0.0036))`.
- Resistance: velocity and forces are multiplied by `exp(-Resistance * dt)` each substep. Speed is clamped to 4 heights/s. Blobs die at `age >= life` or when leaving the window `x < -1.5, x > aspect + 1.5, y < -1.5, y > 2.5`.

### Radius and Influence Map
`base(t) = mix(BirthSize/100, DeathSize/100, t) * jitter * env(t)`, `t = clamp(age/life, 0, 1)`, where `env` is: Blob out `1 - smoothstep(0.55, 1, t)`; Blob in `smoothstep(0, 0.4, t)`; Blob in & out `smoothstep(0, 0.3, t) * (1 - smoothstep(0.7, 1, t))`; Blob out sharp `1 - smoothstep(0.94, 1, t)`; Constant Blobs `1` (radius still blends linearly from birth to death size).

### Rendering and shading
- Pixel coordinates are converted to layer-height units (`(x+0.5)/height`, `(y+0.5)/height`). For each live blob with distance `d` to its centre, the signed field is `f = radius - d`; only blobs inside `radius + 0.0975` are visited. Blobs are combined with polynomial smooth-max union (blend width `k = 0.045`, i.e. 4.5 % of layer height), giving gooey merging necks. Coverage alpha is `smoothstep(-aa, aa, field)` with `aa = max(0.75/height, 0.006)`.
- Shading normals are the weight-normalised, clamped sphere normals of all contributing blobs (`weight = clamp(1 + f/k, 0, 1)^2`, radial component clamped to 0.94), which hides seams between merged blobs.
- Reflection map: the source layer is sampled with one bilinear tap per channel at `(dom_cx*height + nx*dom_r*height*2.6, dom_cy*height + ny*dom_r*height*2.6)` using the dominant (largest field) blob centre/radius; the sample is un-premultiplied and mixed 22 % toward a neutral silver tint. Empty source pixels fall back to (0.55, 0.58, 0.62).
- Effect Light: Distant Light uses `L = normalize(cos d, sin d, h)` with `d = radians(Light Direction)`, `h = Light Height/100`; Point Light uses `L = normalize(Light Position*aspect - pixel, h)`, with h in layer-height units (negative h puts the light behind the layer). Light Intensity is a percent multiplier (100 = 1.0) and Light Color tints it. AE Lights ignores the Light group completely and uses a fixed neutral key light `(-0.4472, -0.5477, 0.7071)`, white, intensity 1.0 (NinoCut has no composition lights).
- Shading: `shin = 2 + 180*(1-Roughness/100)^2`; `spec = Specular/100 * intensity * max(N.H, 0)^shin * smoothstep(0, 0.12, N.L)`; `kd = Diffuse/100 * max(N.L, 0) * intensity`; `color = env * (Ambient/100 + kd * lightColor) + spec * mix(lightColor, env, Metal/100)`. Final output is clamped and premultiplied by alpha; background pixels are transparent.

## Parameters
| Name | Type | Default | Range / options | Notes |
| --- | --- | --- | --- | --- |
| radius_x | float | 0.26 | 0..1 | producer semi-axis, fraction of layer width |
| radius_y | float | 0.18 | 0..1 | producer semi-axis, fraction of layer height |
| producer | vec2 | [0.5, 0.55] | normalized X,Y | producer centre, anchor for Direction/Twirl/Vortex |
| direction | float | 0 | -360..360 deg | flow direction, swirl phase, Vortex rotation speed |
| velocity | float | 24 | -300..300 (% height/s) | birth speed; negative reverses direction |
| birth_rate | float | 4.2 | 0..60 /s | emitted blobs per second |
| longevity | float | 3.2 | 0.2..10 s | non-animatable per manual guidance |
| resistance | float | 0.9 | 0..8 /s | viscous drag rate |
| gravity | float | 30 | -200..200 (% height/s^2) | down for most modes, up for positive Gravity in Fire/Vortex |
| extra | float | 15 | 0..100 | mode-dependent: cone degrees, oscillation, randomness, fractal variation or swirl deceleration |
| animation | enum | Explosive | 12 documented models | see list above; animatable |
| blob_influence | float | 45 | 0..100 % | attraction of smaller blobs toward larger blobs |
| influence_map | enum | Blob in & out | Blob out, Blob in, Blob in & out, Blob out sharp, Constant Blobs | radius envelope over life |
| blob_birth_size | float | 10 | 0..40 (% height, radius) | nominal radius at birth |
| blob_death_size | float | 19 | 0..40 (% height, radius) | nominal radius before death |
| using | enum | Effect Light | Effect Light, AE Lights | light source selection |
| light_intensity | float | 110 | 0..400 % | Effect Light power |
| light_color | color | #ffffff | color | Effect Light tint |
| light_type | enum | Distant Light | Distant Light, Point Light | Effect Light model |
| light_height | float | 65 | -150..300 (% height, Z) | Z distance above layer plane; negative = behind |
| light_position | vec2 | [0.35, 0.3] | normalized X,Y | Point Light position |
| light_direction | float | -55 | -360..360 deg | direction toward Distant Light (0 right, 90 down) |
| ambient | float | 28 | 0..200 % | white ambient reflection |
| diffuse | float | 72 | 0..200 % | diffuse reflection |
| specular | float | 85 | 0..200 % | highlight intensity |
| roughness | float | 22 | 0..100 % | opposite of shininess; spreads the highlight |
| metal | float | 65 | 0..100 % | 100 = highlight reflects layer/reflection color, 0 = light color |

All parameters except `longevity` are animatable (documented rule: "almost all controls can be animated dynamically", Longevity should remain static). All Light controls marked "(Supervised)" in the manual keep that label in the UI group "Light"; when Using = AE Lights they are ignored.

## Presets
| Preset | Character |
| --- | --- |
| liquid_fountain | Direction -90 deg upward nozzle with gravity, Blob in & out |
| explosive_burst | Explosive spread with Blob out shrink |
| molten_drip | Slow heavy warm-lit drips from the top edge, Blob out sharp |
| chrome_twirl | Twirl swirl, Blob in, sharp chrome highlight |
| vortex_funnel | Vortex funnel lifted by Gravity, Blob in & out |
| fire_plume | Rising Fire blobs with Extra oscillation, warm tint |
| bi_jet | Equal-speed Bi-Directional Normalized jets, merging |
| gooey_metaballs | Slow dense Explosive pool, Blob Influence 90 |
| molten_gold | Twirly gold look, Point Light, Constant Blobs |
| ae_lights_teal | Twirly blobs with the AE Lights neutral fallback light |

## Clean-room approximations and limits
- Live blob pool capped at 128 (state arrays 128 slots). If Birth Rate x Longevity exceeds 128, extra emissions are skipped (documented particle-count cap).
- To stay inside the 200M fuel budget at larger frames, the render loop visits every live blob per pixel (3 state reads per blob, no spatial index) and uses at most one bilinear source tap per covered pixel. Default and presets keep Birth Rate x Longevity near 11..15; heavy parameter combinations (large Birth Rate and Longevity) can exhaust fuel on large frames. 64x64, 128x128 and 256x256 single-frame renders of the default and every preset, plus a 6-frame 64x64 liquid_fountain sequence, are verified within the 200M fuel budget.
- AE Lights has no equivalent in NinoCut, so it is approximated by a fixed neutral key light; Light group controls are unused in that mode.
- Blobs are simulated in 2D (no Z motion, no camera/motion blur; manual notes no Native Motion Blur and no AE Camera support). Blob Influence produces attraction visually; blobs are not physically removed when they touch (merging comes from the smooth-union field).
- Fractal Explosive uses value-noise fbm2 in place of the undocumented Cycore fractal model, so Direction changes are not interpolated (as documented).
- Jet and Jet Sideways inherit producer motion through a finite difference of the Producer parameter and require animating Producer to show a strong jet (as documented).
- Blob Influence attraction is deliberately clipped (weight <= 55, speed <= 4 heights/s) to keep the Euler simulation stable.
- 32-bpc / MFR / GPU flags from Adobe's effect list do not apply to NinoCut's RGBA8 WASM plugin.

## Build and test
```powershell
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_mr_mercury' --check --json
& 'D:\fx\ninocut-sdk-v1.7.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\cc_mr_mercury' --json
```
License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
