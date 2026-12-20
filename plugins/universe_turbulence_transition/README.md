# Turbulence Transition (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_turbulence_transition`, a clean-room remake of the Maxon / Red Giant **Universe** Transitions effect Turbulence Transition (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_turbulence-transition.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

- **Progress early-outs:** `Mix <= 0` copies the exact source pixels; `Mix >= 100` copies the exact `to` input (both direct nearest-copy branches, no noise evaluation). Intermediate values run the transition.
- **Animation:** the 0..1 progress is eased before comparison: Linear Tween (p), Ease In (p^2), Ease Out (1-(1-p)^2), Ease In Out (smoothstep), Exponential (piecewise pow 2.6) or Hold (step at 50%).
- **Fractal field:** `fbm3(u*freq, v*freq, z, seed, octaves)` with aspect-correct coordinates relative to frame height, `freq = 1.2 + 1.8*Noise Detail`, `octaves = round(Noise Complexity)` in 1..5, and `z = time * Noise Speed * 0.012 + seed * 13.7` so the pattern evolves over time.
- **Patterns:** Clouds = smoothstepped plain fBm; Billowed = smoothstepped `|2n-1|`; Ridged = `1 - smoothstepped |2n-1|`; Plasma = sine-warped bands blended with smoothstepped fBm. The exact vendor fractal basis is unpublished; these are clean-room variants.
- **Transition Type:** Dissolve uses the pattern field alone. The eight directional modes mix 60% pattern field with 40% linear gradient (left/top = 0 -> right/bottom = 1), so `to` appears first from the named edge/corner.
- **Reveal:** `bw = clamp((easedMix - field)/0.05 + 0.5, 0, 1)`; `bw <= 0.001` copies source, `bw >= 0.999` copies `to`, otherwise the two nearest samples are mixed per channel (RGBA).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Transition progress from the outgoing source (0%) to input 'to' (100%). Keyframe 0..100; 0 and 100 are exact passthroughs. |
| pattern | enum | "Clouds" | Clouds, Billowed, Ridged, Plasma | Modify the Transition | Fractal turbulence pattern driving the dissolve: Clouds (plain fBm), Billowed (rounded billows), Ridged (sharp ridges) or Plasma (swirling sine-warped bands). |
| transition_type | enum | "Dissolve" | Dissolve, Top Left, Top Middle, Top Right, Left Edge, Right Edge, Bottom Left, Bottom Middle, Bottom Right | Modify the Transition | Direction the second layer appears from: Dissolve spreads the noise field evenly; the eight directional modes bias the noise field with a linear gradient from that edge/corner. |
| animation | enum | "Linear Tween" | Linear Tween, Ease In, Ease Out, Ease In Out, Exponential, Hold | Modify the Transition | Interpolation style applied to Mix before the reveal threshold. Linear Tween is documented by the vendor; the other five names are clean-room easing choices because the vendor list is unpublished. |
| noise_speed | float | 100 | 0..400 | Modify the Transition | How fast the fractal pattern evolves over time (0 = frozen, 400 = maximum documented value, frantic/flickering look). |
| noise_detail | float | 1 | 0..10 | Modify the Transition | Scale/detail of the noise map (documented default 1). Higher values up to 10 shrink the map and add more gradient pattern; lower toward 0 enlarge it (frequency = 1.2 + 1.8 * Detail). |
| noise_complexity | int | 3 | 1..5 | Modify the Transition | Fractal complexity from 1 (simplified look) to 5 (peak chaos); maps to the fBm octave count. |
| noise_seed | int | 1 | 0..99999 | Modify the Transition | Changes the starting point of the noise map for uniqueness and variety. |

## Inputs and output

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming footage (Transition B / shot B) revealed as Mix rises; supply with --effect-input to=<image>. |

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| cloud_dissolve | Soft cloud-like noise dissolve with the default detail. | pattern="Clouds", transition_type="Dissolve", animation="Linear Tween", noise_speed=60, noise_detail=1, noise_complexity=3, noise_seed=7 |
| billowed_ease | Rounded billowed pattern with Ease In Out pacing. | pattern="Billowed", transition_type="Dissolve", animation="Ease In Out", noise_speed=120, noise_detail=2, noise_complexity=4, noise_seed=21 |
| ridged_left_wipe | Sharp ridged noise biased from the left edge with Ease Out. | pattern="Ridged", transition_type="Left Edge", animation="Ease Out", noise_speed=80, noise_detail=3, noise_complexity=5, noise_seed=42 |
| plasma_storm | Plasma pattern evolving at the documented maximum Noise Speed of 400. | pattern="Plasma", transition_type="Dissolve", animation="Linear Tween", noise_speed=400, noise_detail=5, noise_complexity=5, noise_seed=3 |
| corner_reveal | Calm low-complexity clouds revealing from the top-left corner. | pattern="Clouds", transition_type="Top Left", animation="Ease In", noise_speed=30, noise_detail=1, noise_complexity=2, noise_seed=11 |
| fine_chaos | Small, highly detailed plasma patches sweeping in from the bottom right. | pattern="Plasma", transition_type="Bottom Right", animation="Exponential", noise_speed=250, noise_detail=8, noise_complexity=5, noise_seed=99 |

## Notes and approximations

- Clean-room from the public help-page description only. Documented facts used: 4 patterns, 9 transition types, Noise Speed max 400, Noise Detail 0..10 with default 1, Noise Complexity 1..5, Mix 0..100, Linear Tween default. Undocumented items are clean-room choices: the easing option names other than Linear Tween, Noise Speed default (100) and seed range (0..99999), the specific fBm basis and pattern formulas, the 60/40 directional bias and the 0.05 soft boundary. The vendor's presets are unpublished; the six presets here are clean-room.
- Sampling is nearest-neighbour with clamped borders; premultiplied RGBA8 is mixed per channel.
- Fuel: one 3D fBm evaluation per pixel (octaves = Noise Complexity) plus at most 2 clip samples; HD frames are near the default fuel budget at complexity 5, lower complexity or resolution is cheaper.
