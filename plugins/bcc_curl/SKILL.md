---
name: mainfx-bcc-curl
description: mainfx-bcc-curl usage notes for the NinoCut MainFX suite.
---

# BCC+ Curl

Use `com.themikudev.mainfx.bcc_curl` (clean-room BCC+ Curl) for self-animating organic curl/bulge/spherize warp regions that drift through the image with a single nearest-neighbour lookup per moved pixel.

- `view` (`Output` | `Grid` | `Grid over Source`, default `Output`), `warp_type` (`Curl` | `Bulge` | `Spherize`, default `Curl`).
- `density` (1..24 cells, default 6), `radius` (1..100 % of half short side, default 22), `warp_amplitude` (0..200 px, default 45).
- Randomizers (0..100 %): `warp_amplitude_randomizer` (35), `warp_direction_randomizer` (50), `radius_randomizer` (35), `flow_direction_randomizer` (25), `flow_speed_randomizer` (25).
- Flow: `flow_direction` (`Right` | `Left` | `Up` | `Down`), `flow_speed` (0..10, default 1), `random_seed` (int 0..9999, default 1; changes layout deterministically).
- Light (Bulge/Spherize, analytic, no lookups): `light_level` (default 0 = off), `light_direction`, `light_elevation`, `light_width`, `light_color`, `shade_level` (default 0), `shade_color`, `specular_level` (default 0), `specular_color`.
- Advanced: `edge_mode` (`Repeat` | `Transparent` | `Reflect` | `Wrap`), `mix_with_original` (0..100 %, default 0; > 0 adds one source read).
- Omitted: Chromatic Separation (multiple lookups), GPU Rendering and shared host controls.
- Fuel: 9 hash2 cell checks (no sampling) + at most 1 nearest lookup (`filter = 0`); zero lookups for neutral, transparent-outside and Grid pixels. HD-safe for 1.8.0 (default 1024 fuel/pixel).
- Presets: gentle_swirl, energetic, bulge_cells, spherize_cells, fast_flow, grid_preview.
- Example: `--effect-preset bulge_cells` or `--effect-params '{"warp_type":"Spherize","density":8,"warp_amplitude":65,"flow_speed":2}'`.
