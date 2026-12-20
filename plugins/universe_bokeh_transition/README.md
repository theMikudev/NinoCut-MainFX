# Bokeh Transition (Universe)

NinoCut MainFX effect `com.themikudev.mainfx.universe_bokeh_transition`, a clean-room remake of the Maxon / Red Giant **Universe** transition **Bokeh Transition** (vendor help page: <https://help.maxon.net/rg/en-us/Content/html/Transitions_bokeh-transition.html>). Not affiliated with or endorsed by Maxon / Red Giant. Implemented only from the public help-page description in the local research notes; no third-party code was used. **source** is the outgoing clip A; the required image input **`to`** is the incoming clip B (supply with `--effect-input to=shot2.png`).

## Behavior

Blends the outgoing source into the incoming input 'to' through the lens-blur look of Universe Bokeh. As Mix goes 0..100, a 13-tap shaped bokeh disc (Shape, Blur Angle, Bokeh Ratio) is applied to both clips with a sin(pi*progress) radius envelope (Blur Amount) and normalized Highlight Boost luminance weighting, peaking mid-transition. Mix 0 is exact source and Mix 100 is exact 'to'.

- **Progress early-outs:** `mix <= 0` returns the exact source pixels; `mix >= 100` returns the exact `to` input (both are direct nearest-copy branches). Intermediate values run the transition.

- **Mix (0..100%, default 0):** transition progress. **Shape** (Triangle, Square, Circle, Pentagon, Hexagon, Heptagon, Octogon, Star), **Blur Amount** (0..1000, default 100), **Blur Angle** (0..360 deg), **Highlight Boost** (-100..100, default 60) and **Bokeh Ratio** (0..100, default 50) share the appearance model of Universe Bokeh.
- **Radius envelope:** local bokeh radius `R = Blur Amount * 0.1 * sin(pi * progress)` pixels, so the blur rises from zero to its peak at Mix 50 and falls back toward zero. The footage crossfade uses `progress` directly. When `R < 0.001` the shader reduces to a single-tap crossfade.
- **13-tap shaped disc:** one center tap, four inner taps at radius 0.5 and eight outer taps at radius 1. Polygon footprint radii use the regular-polygon apothem formula; Star uses a 5-point, inner-radius-0.45 outline. Bokeh Ratio squeezes axes by `2^(+/-0.8*q)` and Blur Angle rotates the footprint clockwise.
- **Highlight Boost:** each tap's straight-color Rec.709 luma becomes a smoothstep(0.35, 0.95) highlight mask; tap weight is `1 + 2.5*hb*mask` for positive boost (up to 3.5x at +100) and `1 + 0.9*hb*mask` for negative boost (down to 0.1x at -100). RGB taps are highlight-weighted and renormalized by their weight sum; alpha uses unweighted disc weights.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| mix | float | 0 | 0..100 % | Getting Started | Transition progress from the outgoing source (0%) to the incoming input 'to' (100%). Keyframe Mix 0..100; 0 and 100 are exact passthroughs. |
| shape | enum | "Circle" | Triangle, Square, Circle, Pentagon, Hexagon, Heptagon, Octogon, Star | Modify the Transition | Highlight shape of the bokeh disc used over both clips. Polygons use n sides with circumradius 1; Star is a 5-point star with outer radius 1 and inner radius 0.45 ("Octogon" is spelled as in the documented Universe shape list). |
| blur_amount | float | 100 | 0..1000 px | Modify the Transition | Peak bokeh blur strength. Local radius R = Blur Amount * 0.1 * sin(pi * progress) pixels, so the bokeh blur rises to the peak at mid-transition and falls again. 0 reduces the effect to a plain crossfade. |
| blur_angle | float | 0 | 0..360 degrees | Modify the Transition | Rotates the shaped bokeh footprint around each pixel; 0 = upright, positive = clockwise on screen. |
| highlight_boost | float | 60 | -100..100 % | Modify the Transition | Relative luminance weighting of bright taps: -100 flattens bright taps to 0.1x, 0 is neutral, +60 up to 2.5x, +100 up to 3.5x. Weights are normalized so uniform areas do not brighten. |
| bokeh_ratio | float | 50 | 0..100 % | Modify the Transition | Squeezes the bokeh shape: 50 = round, lower values stretch vertically (0 = tall 0.57 x 1.74), higher values stretch horizontally (100 = wide 1.74 x 0.57), area-preserving 2^(+/-0.8*q). |

## Inputs and output

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| to | image | yes | Incoming footage (clip B) revealed by the transition; supply with --effect-input to=<image>. |

- Output formats: `rgba8`; dimensions: `same`.

## Presets

| Preset | Description | Key values |
| --- | --- | --- |
| peak_bokeh | Circle bokeh at half transition with a strong 300 px peak blur and documented Highlight Boost 60. | mix=50, shape="Circle", blur_amount=300, blur_angle=0, highlight_boost=60, bokeh_ratio=50 |
| star_shimmer | Rotated 5-point star bokeh at 45 degrees with high highlight boost. | mix=50, shape="Star", blur_amount=400, blur_angle=45, highlight_boost=100, bokeh_ratio=50 |
| anamorphic_squeeze | Wide horizontally squeezed square bokeh, like an anamorphic lens (Bokeh Ratio 88). | mix=50, shape="Square", blur_amount=600, blur_angle=0, highlight_boost=70, bokeh_ratio=88 |
| vertical_soft | Vertically stretched soft circle bokeh (Bokeh Ratio 12). | mix=50, shape="Circle", blur_amount=350, blur_angle=0, highlight_boost=30, bokeh_ratio=12 |
| falling_soft | Late-transition circle bokeh at 68% Mix with a wide 600 px blur and subdued highlights. | mix=68, shape="Circle", blur_amount=600, blur_angle=45, highlight_boost=20, bokeh_ratio=50 |
| full | Fully on the incoming image (Mix 100%). | mix=100, shape="Circle", blur_amount=100, blur_angle=0, highlight_boost=60, bokeh_ratio=50 |

## Clean-room approximations and fuel

- **Fuel:** single shader pass, no loops over pixels/passes and no aux buffers. Mid-transition costs 13 taps x 2 clips x 4 RGBA channels = 104 nearest reads (`filter=0`), plus shape/hash math; endpoints cost a single copy and zero extra taps. Blur Amount 0 or near-endpoint `R < 0.001` costs 8 nearest reads (one center sample per clip and channel).

## Build and usage

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_bokeh_transition' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_bokeh_transition' --out 'D:\fx\ninocut-fx-test\wave20\universe_bokeh_transition\plugin.wasm' --no-package --json
ninocut render start project.json --output out.mp4 --frames 0:60 --effect-plugin com.themikudev.mainfx.universe_bokeh_transition --effect-input to=./shot_b.png --effect-preset peak_bokeh --effect-params '{"mix":{"keyframes":[{"frame":0,"value":0},{"frame":59,"value":100}],"interpolation":"linear"}}' --session-id <ID> --json
```

License MIT.
