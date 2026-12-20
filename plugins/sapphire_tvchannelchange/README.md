# TVChannelChange

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_tvchannelchange` — a single-shader remake of the documented Boris FX Sapphire 2027 **TVChannelChange** transition (S_TVChannelChange, category Other Transitions), implemented from public documentation summaries and parameter descriptions only. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_tvchannelchange`
- Output: `rgba8`, dimensions `same` (premultiplied RGBA channels)
- Inputs: implicit `source` (outgoing/current layer) and required image input `to` (`--effect-input to=<image>`; incoming/background layer)
- Presets: 8; parameters: 36

## Behavior

- **Progress** runs 0..1. Effective progress <= 0.000001 returns source RGBA unchanged; >= 0.999999 returns `to` RGBA unchanged (nearest at the same pixel). **Dissolve On from Bg** reverses; **Auto Trans** uses frame/(duration*fps - 1) and stays 0 for single-frame renders.
- **Timeline**: with Dead Time Duration D > 0, the dead window is [A,B] = [Start*(1-D), A+D]. Before A: source with badness = p/A. After B: to with badness = 1 - (p-B)/(1-B). Inside: Style Black stays black with no artifacts; Style Static Over Black keeps artifacts over black; Style Static Over Dissolve crossfades source to to while artifacts continue at full strength. With D = 0 the channel switches at Start without a dead window and badness ramps 0..1 before Start and 1..0 after it.
- **Reception** master-scales artifacts after multiplying by badness: rec = Reception * badness. Default 1.6, 0 disables every reception artifact. Badness is 0 at the clean clip endpoints and 1 in dead air.
- **Static and interference** are evaluated on a square TV-pixel grid (cell width W/Tv Pixels): animated hash noise gated by Static Density, and moving colored dots driven by Frequency, Dots Speed and Jitter Amount. **Ghosting** adds one multipath echo shifted left by 6-12% of width and slightly down.
- **Hold**: horizontal hold shifts rows by a capped H Octaves sine sum (H Frequency, H Time Vary); vertical hold shifts the picture by a rolling gated sine phase (V Frequency, V Speed, V Random). Outside the held frame, areas within Border Width/Border Height show blanking-interval dots and lines scaled by Border Data; beyond them is black.
- **Hum bars, color stripes, scanlines**: two rolling sine bars modulate base brightness (Bars Brightness, capped reception 2); three phase-shifted RGB sine bands add Color Stripes Amplitude; alternating TV rows are subtly darkened proportional to capped reception.
- **Grade**: hue rotation about the luma axis by Hue Shift*180 degrees, saturation about luma, RGB scaled by Scale Lights*Tint Lights plus Offset Darks plus Tint Darks*(1 - luma). Output alpha is always 1 (opaque television picture).

## Clean-room math

1. Timeline (D > 0): A = Start*(1-D), B = A + D. p < A: wS = 1, wT = 0, bad = clamp(p/A,0,1). p > B: wS = 0, wT = 1, bad = 1 - clamp((p-B)/(1-B),0,1). A <= p <= B: local = (p-A)/D; Black: wS = wT = 0, bad = 0; Static Over Black: wS = wT = 0, bad = 1; Static Over Dissolve: wS = 1-local, wT = local, bad = 1. If D = 0: p < Start gives wS = 1, wT = 0, bad = p/Start; otherwise wT = 1, bad = 1 - (p-Start)/(1-Start). rec = clamp(Reception,0,8)*bad.
2. TV grid: pixel width cw = W / clamp(Tv Pixels,1,4096); cell indices tx = floor(x/cw), ty = floor(y/cw). Downsample samples at ((tx+0.5)*cw - 0.5, (ty+0.5)*cw - 0.5), otherwise at (x,y).
3. Horizontal hold: H = sum_{k=1..Oct} sin(2*pi*(by/H * HFrequency * k * 0.5 + time*(0.17+0.11k) + seed*17*0.37k))/k divided by sum(1/k). shiftX = rec * clamp(Hold,0,4) * W * 0.05 * H * (1 + 0.35*HTimeVary*sin(2*pi*(time*0.27 + seed*17*0.11))). Vertical hold: vph = fract(time*VSpeed*0.11 + 0.07*VRandom*noise1(time*0.73, seed*17+11) + seed*0.04); gate = 0.6 + 0.4*sin(2*pi*(time*VFrequency*0.11 + seed*17*0.29)); shiftY = rec*vHold*H*0.18*sin(2*pi*vph)*gate. Held sample = (by - shiftY, bx - shiftX).
4. Base sampling: each active clip (wS for source, wT for to) returns its stored RGB at held coordinates when inside its frame; otherwise the blanking border value bval when outside distances fit Border Width*W and Border Height*H, else 0. bval = (0.02 + BorderData*(0.14*step(0.84, hash3(tx,ty,frame+seed*17)) + 0.05*step(0.90, hash2(floor(ty*0.25+frame*0.19), seed*17*0.9+3)))) * vbi, where vbi is 0.55+0.45*step(0.5, fract(ty*0.13+frame*0.21)) when vertically outside, else 1. Ghost echo at coords shifted by (W*(0.06+0.015*Ghosting), H*0.012) inside each clip frame adds weight clamp(rec*Ghosting*0.22,0,0.85) scaled by clip weight.
5. Hum bars: phase = y/H*2 - time*0.35; b1 = 0.5+0.5*sin(2*pi*phase), b2 = 0.5+0.5*sin(2*pi*(phase*2.3+0.17)); multiplier = max(0.15, 1 + Bars*min(rec,2)*((b1-0.5)*0.6 + (b2-0.5)*0.25)) applied to base RGB. Static: if hash3(tx+frame*0.37+1, ty+frame*1.13+2, seed*17*0.76+frame*0.71) < StaticDensity, add (hash3(tx*1.31+5, ty*1.17+9, seed*17*0.64-frame*0.33)-0.5)*2*StaticAmplitude*rec*0.55 to RGB.
6. Interference: jitter = (hash3(tx+2,ty+5,frame+4)-0.5)*Jitter*0.03 (and similar for y); u = (tx + DotsSpeed.x*time*0.06 + jx, ty + DotsSpeed.y*time*0.06 + jy). Dot mask = smoothstep(0.60,0.78, noise2(u.x*Frequency*0.41, u.y*Frequency*0.41, seed*17*0.41+frame*0.61)); each RGB channel gets an independent hashed signed color at amplitude mask*Interference*rec*0.45. Color stripes add sin(2*pi*(x/W*4 + y/H*1.5 + time*0.35 + channelOffset))*ColorStripes*rec*0.25. Scanline factor = 1 - 0.10*min(rec,2)*step(0.5, fract(ty*0.5)).
7. Grade: RGB hue rotation matrix with theta = pi*HueShift, hk = (1-cos(theta))/3, hq = sin(theta)/sqrt(3); then c = luma + (c-luma)*Saturation; then c = c*ScaleLights*TintLights + OffsetDarks + TintDarks*(1 - clamped luma); clamp to 0..1, alpha 1.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| progress | float | 0.5 | 0..1 | Transition ratio 0..1. Effective 0 returns source exactly; effective 1 returns to exactly. Dissolve On from Bg reverses. Ignored when Auto Trans is on. |
| transition_dir | enum | "Dissolve Off to Bg" | Dissolve Off to Bg, Dissolve On from Bg | Dissolve Off to Bg transitions from source to to; Dissolve On from Bg computes 1 - Progress. |
| auto_trans | bool | false | bool | Off: drive the transition with Progress. On: compute progress automatically as frame/(duration*fps-1), clamped 0..1. |
| reception | float | 1.6 | 0..8 | Master scale for all reception artifacts (static, interference, ghosting, holds, hum bars, color stripes, scanlines). 0 gives perfect reception and zero artifacts; scaled per-pixel by badness (0 at clean clip ends, 1 at dead air). |
| dead_time_style | enum | "Static Over Black" | Black, Static Over Black, Static Over Dissolve | What appears between channels: Black (no signal, no artifacts), Static Over Black (reception artifacts over black), or Static Over Dissolve (source dissolves into to while artifacts are applied to both). |
| dead_time_duration | float | 0.2 | 0..1 | Fraction of the transition spent in dead air. 0 disables dead air and cuts at Dead Time Start. |
| dead_time_start | float | 0 | 0..1 | Where in the transition the channel change begins. Dead window is [start*(1-duration), start*(1-duration)+duration]. 0 goes straight to dead air at the start; 1 snaps the second channel in from dead air at the end. |
| interference_amp | float | 0.6 | 0..4 | Amplitude of semi-regular colored interference dots moving with Dots Speed and jittering with Jitter Amount. Scaled by Reception. |
| ghosting | float | 0.6 | 0..4 | Strength of a multipath echo copy shifted left by about 6-12% of frame width and slightly down. Weight = clamp(Reception*Ghosting*0.22, 0, 0.85). Scaled by Reception. |
| horizontal_hold | float | 0.5 | 0..4 | Amplitude of semi-random horizontal line shifting driven by a capped H Octaves sine sum and H Frequency, modulated over time by H Time Vary. Scaled by Reception. |
| vertical_hold | float | 0.8 | 0..4 | Amplitude of rolling vertical displacement driven by a rolling sine phase gated by V Frequency with V Random wobble and V Speed. Scaled by Reception. |
| bars_brightness | float | 0.3 | 0..4 | Strength of two interacting hum bars rolling vertically and modulating image brightness. Scaled by min(Reception, 2). |
| color_stripes_amplitude | float | 0.2 | 0..4 | Amplitude of rolling phase-shifted RGB color stripes added to the picture. Scaled by Reception. |
| static_amplitude | float | 0.8 | 0..4 | Brightness scale of animated black/white TV-pixel static noise. Scaled by Reception. |
| static_density | float | 0.7 | 0.01..1 | Fraction of TV pixels that receive static noise (hash threshold). Higher values give denser snow. |
| frequency | float | 1.28 | 0..500 | Spatial frequency of the interference dot field. The pattern is very sensitive to this value; fractional values around 1.2-1.4 work well. |
| dots_speed | vec2 | [100,-10] | vec2 | [x,y] drift speed of the interference dot pattern over time (scaled by 0.06 per second in TV-pixel units). Components clamp to -5000..5000. |
| jitter_amount | float | 10 | 0..1000 | Random per-frame jitter added to the dot pattern coordinates (up to +/-0.015 x Jitter Amount TV pixels per axis). |
| h_frequency | float | 1.25 | 0..64 | Vertical spatial frequency of the horizontal-hold wave sum. |
| h_time_vary | float | 0.5 | 0..4 | Modulates horizontal-hold amplitude over time: amplitude factor = 1 + 0.35*H Time Vary*sin(2*pi*(time*0.27 + seed*0.11)). |
| h_octaves | int | 3 | 1..10 | Number of harmonic octaves (1..10) summed for horizontal hold, normalized by the harmonic sum. More octaves give a spikier waveform. |
| border_width | float | 0.05 | 0..1 | Width of the blanking-interval border band outside each side of the frame; exposed when holds shift the picture. Filled with Border Data dots/lines. |
| v_frequency | float | 2 | 0..64 | Frequency of the gate modulating vertical-hold rolling amplitude over time. |
| v_speed | float | 1 | -16..16 | Average speed of the vertical-hold rolling phase; negative values roll in the opposite direction. |
| v_random | float | 0.1 | 0..4 | Random wobble added to the vertical-hold rolling phase using deterministic noise1; 0 gives smooth periodic rolling. |
| border_height | float | 0.1 | 0..1 | Height of the blanking-interval border band outside the top/bottom of the frame, filled with Border Data. |
| border_data | float | 1 | 0..10 | Brightness of dots and lines in the vertical blanking interval specified by Border Width/Border Height. |
| hue_shift | float | 0 | -1..1 | Rotates hue by Hue Shift*180 degrees (-1..1 full turn halves). 0 leaves colors unchanged. |
| saturation | float | 1 | 0..4 | Scales color saturation around luma. 0 gives monochrome; 1 unchanged. |
| scale_lights | float | 1 | 0..8 | Scales the graded picture brightness. |
| offset_darks | float | 0 | -2..2 | Adds this gray value to the result (negative deepens contrast, positive lifts blacks). |
| tint_lights | color | "#ffffff" | color | Multiplies lights by this color (RGB 1,1,1 leaves colors unchanged). |
| tint_darks | color | "#000000" | color | Adds this color scaled by darkness (1 - luma) to the result. A dark red-orange gives a vintage negative-film cast. |
| tv_pixels | int | 720 | 1..4096 | Number of TV pixels across the frame width; controls the cell size of static, interference, scanlines, dots and dropouts in this clean-room implementation. |
| downsample | bool | true | bool | When on, image samples snap to square TV-pixel cell centers; off samples at full output resolution. |
| seed | float | 0.123 | 0..1000 | Seed for repeatable hashed static, interference, hold wobble and border data. Same seed and frame give the same pattern. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source (implicit) | image | yes | Outgoing / foreground clip; starts the transition at progress 0. |
| to | image | yes | Incoming / background clip supplied with `--effect-input to=<png>`; ends the transition at progress 1. |

## Presets

| Preset | Parameters | Description |
| --- | --- | --- |
| classic_channel_change | `{"progress":0.5,"reception":1.6,"dead_time_style":"Static Over Black","dead_time_duration":0.2,"dead_time_start":0,"tv_pixels":720,"downsample":true}` | Documented defaults at 50%: Reception 1.6, Static Over Black, Dead Time Duration 0.2, Start 0, TV Pixels 720, Downsample on. |
| dead_air_static | `{"progress":0.1,"dead_time_style":"Static Over Black","dead_time_duration":0.2,"dead_time_start":0,"reception":2,"static_amplitude":1.1,"interference_amp":0.9}` | 10% progress inside the dead window with Static Over Black artifacts at full strength. |
| dead_air_dissolve | `{"progress":0.1,"dead_time_style":"Static Over Dissolve","dead_time_duration":0.2,"dead_time_start":0,"reception":2,"static_amplitude":0.9}` | 10% progress inside a Static Over Dissolve dead window: outgoing dissolves into incoming under heavy artifacts. |
| outgoing_bad_reception | `{"progress":0.5,"dead_time_start":1,"dead_time_duration":0.2,"reception":2.2,"horizontal_hold":0.9,"vertical_hold":0.9,"ghosting":0.8,"bars_brightness":0.5}` | 50% with Dead Time Start 1 so the outgoing clip visibly degrades before dead air (lavfi-style bad signal look). |
| incoming_recovery | `{"progress":0.75,"dead_time_start":0,"dead_time_duration":0.2,"reception":1.4,"interference_amp":0.5,"static_amplitude":0.5,"horizontal_hold":0.3,"vertical_hold":0.5}` | 75% with classic timeline: incoming clip recovering with dipped reception. |
| clean_reception_hard_cut | `{"progress":0.5,"reception":0,"dead_time_duration":0,"dead_time_start":0.5,"downsample":false,"tv_pixels":1024}` | Reception 0 and Dead Time Duration 0 with Dead Time Start 0.5: a clean hard channel switch without artifacts. |
| heavy_interference | `{"progress":0.25,"reception":2.8,"interference_amp":2.2,"static_amplitude":1.3,"static_density":0.9,"bars_brightness":0.9,"color_stripes_amplitude":0.7,"jitter_amount":60,"frequency":1.37}` | Strong colorful interference, dense static, hum bars and color stripes at 25% into the incoming clip. |
| retro_tinted_roll | `{"progress":0.1,"dead_time_style":"Static Over Dissolve","dead_time_duration":0.24,"dead_time_start":0.05,"reception":2.2,"tv_pixels":360,"horizontal_hold":1.4,"vertical_hold":1.2,"border_data":2,"hue_shift":0.08,"saturation":0.75,"tint_lights":"#ffe9c4","tint_darks":"#0b1a20","scale_lights":1.05}` | Static Over Dissolve dead air with strong horizontal/vertical hold, coarse 360-line TV pixels, hue shift and warm tint lights/dark teal darks. |

## Clean-room approximations and fuel

- Sapphire documents controls and defaults but not internal formulas. Timeline/badness mapping, hold waveforms, ghost offset, hum-bar and color-stripe phases, static/interference patterns, scanline darkening and grade equations are clean-room NinoCut choices adapted from MainFX TV-style procedural patterns.
- Sapphire notes that these are typical artifacts and uses terms like semi-regular dots, rolling bars and multipath ghosts without exact scale formulas. NinoCut uses one echo rather than multiple ghost copies; Border Height describes static bright dots/lines. The dead interval is modeled as [Start*(1-Duration), Start*(1-Duration)+Duration] so Start 0 enters dead air immediately and Start 1 ends with dead air.
- The documented Flip/Download and some range-any controls are bounded here for predictable rendering (Reception 0..8, dead times 0..1, interference/ghosting/holds/bars/color stripes 0..4, Static Density 0.01..1, Frequency 0..500, Dots Speed components -5000..5000, Jitter 0..1000, H Frequency 0..64, H Octaves 1..10, V Frequency 0..64, V Speed -16..16, V Random 0..4, border sizes 0..1, Border Data 0..10, Hue Shift -1..1, Saturation 0..4, Scale Lights 0..8, Offset Darks -2..2, Tv Pixels 1..4096).
- Sapphire shared controls (Mocha mask/tracking, OCIO color management, Load/Save Preset, host motion blur, effect camera) are not exposed. All image sampling uses nearest lookup (filter 0); TV-pixel downsampling is nearest grid snapping.

- **Fuel / limits:** Single pass, no buffers/state, nearest sampling only. At most 6 image reads per active clip (3 main + 3 ghost) and at most 12 reads per pixel when source and to are both blended (Static Over Dissolve); Hold loops at most 10 iterations for H Octaves. Consumed fuel is dominated by the bounded hold loop and arithmetic. Under SDK 1.8.0 the host grants `min(max_fuel, 200,000,000 + width*height*1024)` fuel per invocation (default cap 2,000,000,000); there is no manifest fuel override.

License MIT. Clean-room NinoCut DSL v3 implementation from public documentation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
