# Sharpen

NinoCut MainFX effect `com.themikudev.mainfx.sharpen`.

Increases contrast where color changes occur by applying a fixed 3×3 cross
(4-neighbour) Laplacian sharpen to RGB. Neighbor samples are read from the
original input, unpremultiplied, edge-clamped, and the result is re-premultiplied
by the unchanged alpha.

## After Effects reference

- Source catalog: **After Effects 27.0.1 → Blur & Sharpen → Sharpen**
  (native Adobe effect; catalog ID `fx-native-sharpen`).
- Adobe's page describes Sharpen as increasing contrast where color changes occur
  and notes that layer quality does not affect it; it does not publish the control
  table. This NinoCut version exposes a single scalar `amount` with a fixed 3×3
  kernel, so it is a control-compatible reimplementation rather than a claim of
  byte-identical output.
- The fixed kernel and nearest-neighbour integer taps are deliberate limits of the
  current NinoCut shader SDK; no radius/loop support exists yet.

## Parameters

| Name | Type | Default | Min | Max | Description |
| --- | --- | --- | --- | --- | --- |
| `amount` | float | `0.5` | `0.0` | `2.0` | Sharpen strength. `0.0` returns the original; higher values increase edge contrast and may clip or halo. |

## Behavior

- **Kernel:** horizontal/vertical cross only (diagonals are not sampled):
  `out = center + amount * (4*center - left - right - up - down)`.
- **Edges:** `sample_*` clamps coordinates, so border pixels repeat edge color.
- **Alpha:** unchanged. Transparent neighbors contribute with straight color 0
  (they are unpremultiplied only when sampled alpha > 0).
- **Determinism:** per-pixel with fixed neighbor taps; no randomness/clock/external
  state.

## Build and test

```powershell
.\Build.exe --dir effects\sharpen --check --json
.\Build.exe --dir effects\sharpen --json
ninocut plugin install effects\sharpen --version 1.0.0 --json
ninocut plugin enable com.themikudev.mainfx.sharpen --json
```

Built with NinoCut plugin SDK 1.3.0.

## License

MIT. Original NinoCut effect source; no third-party assets are bundled.
