# Channel Surf (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_channel_surf`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Channel Surf** (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_channel-surf.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

Transitions from source A to the incoming input 'to' like changing channels on an old analog television. A clean-room two-phase sequence first shows the selected Source (Video, generated Color Bars or Black), then moves to 'to' with Cut, Dissolve, Slide Down or Slide Up, layering deterministic fractal noise, skew shear, strobing brightness flicker, tonal glow, tint, an optional magnified secondary overlay, animated turbulence displacement and scrolling scanlines. Exact passthroughs at Mix 0 and Mix 100.

- **Progress early-outs:** `mix <= 0` returns the exact source pixels; `mix >= 100` returns the exact `to` input (both are direct nearest-copy branches). Intermediate values run the transition.

- **Two phases:** Mix 0..45% shows the selected **Source** (outgoing Video, generated 7-bar Color Bars, or Black); Mix 45..100% moves to `to` with **Video Transition**:
  - **Cut:** switches to `to` as soon as the second phase starts.
  - **Dissolve:** crossfades by `post = clamp((progress - 0.45) / 0.55, 0, 1)`.
  - **Slide Down:** the Source side exits downward (sampled at `y - height*post`) while `to` enters from the top (sampled at `y + height*(1-post)`).
  - **Slide Up:** the Source side exits upward while `to` enters from the bottom.
- **Envelope and easing:** artifacts use `env = sin(pi * progress)`; **Ease In Distortion** multiplies it by `smoothstep(0, 0.45, progress)`. **Hold A/B Frames** pins the first 6% to exact source and the final 6% to exact `to` (clean-room host-agnostic interpretation of the vendor toggle).
- **Skew and Turbulence:** sample coordinates are sheared by `skew * 0.35 * env * (y - height/2)`; two animated value-noise lookups displaced by `turbulence_displacement * 0.1 * env` pixels (speed advances the noise time as `time * speed * 0.02`). All clipping uses nearest sampling.
- **Secondary Image Overlay:** magnifies the outgoing source around the frame center by **Overlay Scale**, adds extra turbulence warp, and blends it over the picture by **Overlay Mix** (times the envelope).
- **Analog TV look:** **Brightness Flicker** multiplies RGB by `1 + flicker/100 * env * (0.35 + 0.95*hash(floor(time*24), 17.7))`; **Glow** adds a tinted tonal halation on luma above 0.35 (no spatial blur); **Tint** mixes toward the Tint colour by `Tint Amount/100 * env`; **Noise** adds 2-octave `fbm2` luminance fuzz plus one chroma-noise tap; **Scanlines** draw scrolling rows with period `max(height/Count, 1)` and thickness in pixels at 2 periods/second, blended by `Opacity/100 * env`.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Transition progress from the outgoing source (0%) to the incoming input 'to' (100%). Keyframe Mix 0..100; 0 and 100 are exact passthroughs. |
| source | enum | "Video" | Video, Color Bars, Black | Modify the Transition | What the first part of the transition shows: the outgoing video source, generated colour bars, or black. |
| video_transition | enum | "Dissolve" | Cut, Dissolve, Slide Down, Slide Up | Modify the Transition | How the second part of the transition moves from the selected Source to the incoming input 'to': hard cut, dissolve, or slide off frame (Slide Down: clip B enters from the top while clip A exits downward; Slide Up: clip B enters from the bottom while clip A exits upward). |
| hold_ab_frames | bool | false | bool | Modify the Transition | When on, pins the first 6% of Mix to an exact copy of source A and the final 6% to an exact copy of 'to', approximating the vendor's hold-first/last-frame behavior in a host-agnostic way. Exact early-outs at 0 and 100 always apply. |
| ease_in_distortion | bool | false | bool | Modify the Transition | When on, multiplies the analog artifact envelope by smoothstep(0, 0.45, progress) so skew, turbulence, glow, noise and tint ease in gradually instead of appearing immediately. |
| noise | float | 25 | 0..100 % | Analog TV Look | Fuzziness of the shot: amplitude of deterministic animated fractal noise (2-octave fbm2) plus a chroma-noise term, scaled by the transition envelope. |
| skew | float | 0 | -1..1 | Analog TV Look | Horizontal shear angle of the picture during the transition (clean-room shear = Skew * 0.35 * envelope * (y - height/2)); negative/positive values skew in opposite directions. Research compares -1 and 1. |
| brightness_flicker | float | 35 | 0..100 % | Analog TV Look | Amount of strobing brightness boost during the transition; gain = 1 + flicker/100 * envelope * (0.35 + 0.95 * per-frame hash) at 24 Hz. |
| glow | float | 25 | 0..100 | Analog TV Look | Brightness-boosted bloom look: highlights above luma 0.35 receive an additive tonal glow scaled by Glow and the transition envelope (single-pass tonal halation, no spatial blur). |
| tint | color | "#4f7cff" | color | Analog TV Look | Colour used to tint the footage during the transition; has no effect when Tint Amount is 0. |
| tint_amount | float | 0 | 0..100 % | Analog TV Look | How strongly Tint colourises the footage, scaled by the transition envelope. 0 disables tint regardless of the Tint colour (research illustrates 0 and 70). |
| secondary_overlay | bool | false | bool | Secondary Image Overlay | When on, overlays a magnified, turbulence-distorted copy of the outgoing source image over the footage during the transition, blended by Overlay Mix. |
| overlay_scale | float | 1.6 | 0.25..5 | Secondary Image Overlay | Magnification factor of the secondary overlay image around the frame centre (higher = larger duplicated features). |
| overlay_mix | float | 35 | 0..100 % | Secondary Image Overlay | Opacity of the secondary distorted overlay over the base footage (scaled by the transition envelope). |
| turbulence_speed | float | 25 | 0..300 | Turbulence | Animation speed of the turbulence displacement field; advances the noise lookup by time * Speed * 0.02. |
| turbulence_displacement | float | 100 | 0..500 px | Turbulence | Strength of animated turbulence distortion; pixel amplitude = Displacement * 0.1 * envelope (research compares 50 and 500). |
| scanline_opacity | float | 25 | 0..100 % | Scanlines | How strongly scrolling horizontal raster lines blend over the footage; scaled by the transition envelope. |
| scanline_count | int | 200 | 1..500 | Scanlines | Approximate number of scrolling scanlines across the frame height (period = height / Count, clamped to at least 1 px); research illustrates 200 and 40. |
| scanline_thickness | float | 2 | 1..16 px | Scanlines | Scanline thickness in pixels (research illustrates 2 and 8 at Count 40). |
| scanline_color | color | "#000000" | color | Scanlines | Colour of the scrolling scanlines. |

## Inputs and output

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming footage (clip B) revealed by the transition; supply with --effect-input to=<image>. |

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| analog_roll | Dissolve through the outgoing video with moderate noise, skew, flicker, blue tint and scrolling scanlines (analog TV roll). | source="Video", video_transition="Dissolve", hold_ab_frames=false, ease_in_distortion=false, noise=30, skew=0.25, brightness_flicker=45, glow=35 |
| color_bars_noise | Opening on colour bars, then dissolving into clip B with heavy fractal noise, blue tint at 70 and thick 100%-opacity scanlines (Count 40, Thickness 8). | source="Color Bars", video_transition="Dissolve", hold_ab_frames=false, ease_in_distortion=false, noise=75, skew=0, brightness_flicker=20, glow=60 |
| slide_down | Classic Slide Down transition with eased-in distortion, light skew and scanlines. | source="Video", video_transition="Slide Down", hold_ab_frames=false, ease_in_distortion=true, noise=20, skew=0.15, brightness_flicker=30, glow=20 |
| slide_up_cut | Starts on black, slides up into clip B with negative skew, magenta tint, stronger flicker and turbulence. | source="Black", video_transition="Slide Up", hold_ab_frames=false, ease_in_distortion=false, noise=15, skew=-0.2, brightness_flicker=50, glow=40 |
| double_image_surf | Hard cut with Secondary Image Overlay enabled (scale 2.2, mix 55) plus negative skew, turbulence and scanlines. | source="Video", video_transition="Cut", hold_ab_frames=false, ease_in_distortion=false, noise=25, skew=-0.35, brightness_flicker=35, glow=45 |
| clean_switch | Minimal analog artifacts: dissolve with all distortion, noise, glow, tint and scanlines disabled. | source="Video", video_transition="Dissolve", hold_ab_frames=false, ease_in_distortion=false, noise=0, skew=0, brightness_flicker=0, glow=0 |

## Clean-room approximations and fuel

- **Fuel:** single pass, no loops over kernels or aux passes. The main path uses 4 nearest taps for clip A, 4 for clip B, 2 noise calls for turbulence, 1 `fbm2(...,2)` + 1 `noise2` for fuzz and 4 optional nearest taps for Secondary Image Overlay. Endpoints cost one nearest copy; Hold A/B pinned edges cost one nearest copy.

## Build and usage

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_channel_surf' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_channel_surf' --out 'D:\fx\ninocut-fx-test\wave20\universe_channel_surf\plugin.wasm' --no-package --json
ninocut render start project.json --output out.mp4 --frames 0:60 --effect-plugin com.themikudev.mainfx.universe_channel_surf --effect-input to=./shot_b.png --effect-preset analog_roll --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' --session-id <ID> --json
```

License MIT.
