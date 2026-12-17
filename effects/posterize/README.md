# Posterize

NinoCut MainFX effect `com.themikudev.mainfx.posterize`.

Quantizes each RGB channel to the nearest of a chosen number of evenly spaced
tonal levels, producing flat bands and abrupt transitions. Alpha is preserved and
RGB math runs on unpremultiplied color.

## After Effects reference

- Source catalog: **After Effects 27.0.1 → Stylize → Posterize**
  (native Adobe effect; catalog ID `fx-native-posterize`).
- Adobe documents `Level` as the number of tonal levels per channel, range 2–255;
  with 2 levels an RGB image gets two tones each for red, green and blue.
- NinoCut default is `32`; Adobe's page does not state a default.

## Parameters

| Name | Type | Default | Min | Max | Description |
| --- | --- | --- | --- | --- | --- |
| `level` | float | `32.0` | `2.0` | `255.0` | Number of tonal levels per RGB channel. |

## Behavior

- **RGB:** for each straight channel `c`, `q = floor(c * (level - 1) + 0.5) / (level - 1)`,
  then clamped to 0–1.
- **Alpha:** preserved unchanged (unpremultiply → quantize → re-premultiply).
- **Edges:** none; pure per-pixel operation.
- **Determinism:** per-pixel, no randomness/clock/external state.

## Build and test

```powershell
.\Build.exe --dir effects\posterize --check --json
.\Build.exe --dir effects\posterize --json
ninocut plugin install effects\posterize --version 1.0.0 --json
ninocut plugin enable com.themikudev.mainfx.posterize --json
```

Built with NinoCut plugin SDK 1.3.0.

## License

MIT. Original NinoCut effect source; no third-party assets are bundled.
