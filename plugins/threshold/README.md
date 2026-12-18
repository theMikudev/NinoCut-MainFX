# Threshold

NinoCut MainFX effect `com.themikudev.mainfx.threshold`.

Converts grayscale or color images to high-contrast black and white using a
luminance threshold. Pixels at or above the threshold become white; darker pixels
become black. Output RGB is premultiplied by the unchanged alpha.

## After Effects reference

- Source catalog: **After Effects 27.0.1 → Stylize → Threshold**
  (native Adobe effect; catalog ID `fx-native-threshold`).
- Adobe's page describes choosing a level as a threshold, with example settings
  44, 70 and 200; it does not publish a formal property table. This implementation
  exposes that level on a 0–255 scale and uses Rec.709 luminance weights
  (`0.2126 R + 0.7152 G + 0.0722 B`). The luminance weights are a NinoCut
  implementation choice because Adobe does not document its exact formula.

## Parameters

| Name | Type | Default | Min | Max | Description |
| --- | --- | --- | --- | --- | --- |
| `level` | float | `127.0` | `0.0` | `255.0` | Threshold on a 0–255 luminance scale. |

## Behavior

- **RGB:** white (`1,1,1`) where `luma * 255 >= level`, black (`0,0,0`) otherwise.
- **Alpha:** preserved unchanged. White output is multiplied by alpha, so
  transparent pixels remain transparent and premultiplied RGB never exceeds alpha.
- **Edges:** none; pure per-pixel operation.
- **Determinism:** per-pixel, no randomness/clock/external state.

## Build and test

```powershell
.\Build.exe --dir effects\threshold --check --json
.\Build.exe --dir effects\threshold --json
ninocut plugin install effects\threshold --version 1.0.0 --json
ninocut plugin enable com.themikudev.mainfx.threshold --json
```

Built with NinoCut plugin SDK 1.3.0.

## License

MIT. Original NinoCut effect source; no third-party assets are bundled.
