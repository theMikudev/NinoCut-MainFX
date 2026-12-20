# LaserBeam

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_laserbeam` (clean-room remake of Boris FX Sapphire 2027 **LaserBeam**, `S_LaserBeam`, category Other Render). Output is `rgba8`, same dimensions, premultiplied RGBA. The current layer/source is the background; an optional **`mask`** input limits the effect.

Animate `position` (or enable `use_time`) to let a glowing beam segment travel from **Start** to **Stop**.

## Clean-room beam math

- **Coordinates**: normalized frame coordinates `nx = (x + 0.5 - width/2) / (width/2)` (x in [-1,1] across the frame) and `ny = (y + 0.5 - height/2) / (width/2)` (aspect-preserving width scale). Start/Stop are shifted by Shift; the axis is `D = Stop - Start`.
- **Position / trajectory**: `q = clamp(pos + Perspective * (pos - pos*pos), 0, 1)` with `pos = Position` or `(frame - Start Time) / Duration` when Use Time is on. The drawn segment spans trajectory parameters `[q*(1+Length) - Length, q*(1+Length)]`, clipped to [0,1]: at q=0 it is fully behind Start, at q=1 it is fully past Stop, so nothing is drawn at either end. Perspective also scales the radius by `1 + 0.6*Perspective*(s - 0.5)`.
- **Beam profile**: for each pixel the along-segment parameter `s` (0 = trailing/back end, 1 = leading/front end), perpendicular distance and end-cap overhang give a pixel distance `d`. The local radius is `max(0.5*Width*width*radius_scale(s)*shape(s), 0.35px)`, where the shape profile is Smooth `sqrt(sin(pi*s))`, Spear `sin(pi*s)^2`, Forward `sin(pi*s)*(0.35+0.65*s)`, Backward `sin(pi*s)*(0.35+0.65*(1-s))`; Smooth blends the profile toward `sin(pi*s)`.
- **Radial color/intensity**: `rn = d / radius`; core body `(1-rn)^(max(0.25, 1+0.35*Softness))` plus a Gaussian halo `0.22*exp(-rn^2*max(0.35, 1.8-0.25*Softness))`, multiplied by `sin(pi*s)` for rounded caps. Color = mix(Core Color, Edge Color, smoothstep(0,1, clamp(rn + 0.5 - Color Balance, 0, 1))). Brightness scales the emission; Fade Back/Front apply `(2s)^FadeBack` on the trailing half and `(2(1-s))^FadeFront` on the leading half.
- **Breakup / Atmosphere**: Breakup multiplies the pixel distance by `1 + 0.9*Breakup*(2*noise2(t*9+2.3, 1.7, 5.1)-1)` (no noise sampled at 0). Atmosphere modulates intensity by `max(0, 1 + Amp*mix(noise3(nx*f*0.5, ny*f*0.5, time*speed+seed), noise3(nx*f, ny*f, time*speed*1.4+5, ...), Detail)*2-1)`.
- **Combine / alpha**: Screen (default) `bg + beam*(1-bg)`, Add `bg + beam`, Beam Only outputs the beam over transparent black. `Affect Alpha` raises output alpha by `clamp(max(beamRGB)*AffectAlpha, 0, 1)` (added to the background alpha; Beam Only uses it as alpha). RGB is clamped to output alpha in Normal mode. All Opaque unpremultiplies the background and outputs alpha 1; Normal composites premultiplied; As Premult shares the Normal path.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| start | vec2 | [-0.444, -0.287] | any | Starting point of the trajectory (normalized coords, 0 = center). |
| stop | vec2 | [0.111, 0.33] | any | Target point of the beam. |
| shift | vec2 | [0, 0] | any | Shifts Start and Stop together. |
| position | float | 0.5 | 0..2 | Position along the trajectory (ignored with Use Time). |
| length | float | 0.5 | 0.001..4 | Drawn segment length in trajectory units. |
| width | float | 0.01 | 0.001..1 | Beam diameter at its widest as a fraction of frame width. |
| laser_shape | enum | Forward | Smooth, Spear, Forward, Backward | Longitudinal shape of the segment. |
| core_color | color | #ffff00 | color | Color at the center of the beam. |
| edge_color | color | #ff0000 | color | Color at the edge of the beam. |
| color_balance | float | 0.5 | 0..1 | Core/edge balance (0 edge dominant, 1 core dominant). |
| brightness | float | 1 | 0..8 | Scales beam brightness. |
| softness | float | 1 | 0..8 | Softness of radial core falloff and halo. |
| fade_back | float | 0 | 0..8 | Fades the trailing (back) half of the beam. |
| fade_front | float | 0 | 0..8 | Fades the leading (front) half of the beam. |
| perspective | float | 0 | -1..1 | Positive pulls the segment nearer to the target and widens the front. |
| use_time | bool | false | bool | Drive position from frame number. |
| start_time | float | 0 | 0..100000 | Start frame in time mode. |
| duration | float | 10 | 0..500 | Flight duration in frames in time mode. |
| breakup | float | 0.05 | 0..1 | Ragged edge noise along the trajectory. |
| smooth | float | 0 | 0..4 | Smooths the shape profile toward the circular profile. |
| atmosphere_amp | float | 0 | 0..4 | Dusty atmosphere amplitude; 0 skips noise sampling. |
| atmosphere_freq | float | 4 | 0.1..20 | Spatial frequency of the atmosphere noise. |
| atmosphere_detail | float | 0.8 | 0..1 | Blend coarse/fine atmosphere octave. |
| atmosphere_seed | float | 0.123 | 0..1000 | Atmosphere noise seed. |
| atmosphere_speed | float | 1 | -20..20 | Evolution speed of the atmosphere over time. |
| combine | enum | Screen | Screen, Add, Beam Only | How the beam is combined with the background. |
| affect_alpha | float | 1 | 0..4 | Scales beam contribution to output alpha. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity model. |
| mask_use | enum | Luma | Luma, Alpha | Channel used for the optional mask. |
| invert_mask | bool | false | bool | Inverts the mask. |
| blur_mask | float | 0.05 | 0..4 | Parity only; mask is unsmoothed. |
| show_start / show_stop / show_shift | bool | true / true / false | bool | UI widget toggles, parity only. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | White uses the beam result, black keeps the source; Mask Use Luma/Alpha, Invert Mask. |

## Presets

| Preset | Description |
| --- | --- |
| default_red_beam | Default Forward yellow/red Screen beam. |
| green_smooth | Smooth cylindrical green beam across the frame. |
| blue_spear_add | Spear blue beam added linearly with light atmosphere. |
| plasma_bolt | Ragged purple plasma bolt, strong Breakup + Atmosphere, Add. |
| time_flight | Time-driven flight over 12 frames. |
| beam_only | Backward-tapered beam over transparent black. |
| thick_saber | Thick soft blue-white saber. |

## Clean-room approximations and fuel

- The beam is a closed-form capsule/profile, not a 3D perspective ray-tracer: Perspective remaps position and scales radius; Start/Stop are 2D coordinates with no depth sorting or motion blur.
- The documented glow/bloom around the beam is represented by the built-in analytic halo; no extra blur taps are taken.
- Breakup uses one 2D value-noise sample per pixel (only when Breakup > 0); Atmosphere uses two 3D noise samples (only when Atmosphere Amp > 0). No spatial tap loops; background is read directly from the current pixel. Single shader, deterministic fuel proportional to pixel count.
- Blur Mask and the Show * toggles are stored for parity only; the mask is evaluated nearest/unsmoothed at the pixel.
