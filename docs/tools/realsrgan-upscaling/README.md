# realsrgan-upscaling

Upscale images with Real-ESRGAN via ONNX Runtime API. Covers API usage, ONNX tile-size debugging, and model config.

---

## Narrative

# Real-ESRGAN Upscaling

Use when the user wants to upscale/enhance photos, hits RealESRGAN ONNX errors, or needs to configure the Real-ESRGAN API service.

## Quick usage

```bash
# 2× upscale
curl -X POST http://<host>:7860/upscale \
  -F "image=@photo.jpg" -F "model=realesrgan-x2plus" -o upscaled.png

# 4× upscale
curl -X POST http://<host>:7860/upscale \
  -F "image=@photo.jpg" -F "model=realesrgan-x4plus" -o upscaled.png
```

API docs at `http://<host>:7860/docs`. Client script: `python3 client.py input.jpg output.png <model-key>`.

## ONNX tile-size debugging

**Symptom:** API returns 500 with:
```
Got invalid dimensions for input: index: 2 Got: 272 Expected: 64
```

**Root cause:** The ONNX model was exported with a **fixed input shape** (e.g. 64×64), but the tile config feeds tiles of a different size. The `Got: X Expected: Y` numbers tell you:
- `X` = tile_size + (2 × tile_pad) for interior tiles, or less for edge tiles
- `Y` = what the ONNX model's input layer expects

**Fix:** In `app/model.py`, set `tile` to match the model's expected input size and `tile_pad: 0` when the model has fixed input dimensions. Models exported with dynamic shapes can use larger tiles + padding.

Example fix for x4plus model with fixed 64×64 input:
```python
MODEL_CONFIGS = {
    "realesrgan-x4plus": {
        "tile": 64,       # ← was 256
        "tile_pad": 0,    # ← was 16
    },
}
```

The x2plus model (tile: 512, tile_pad: 16) works because it was exported with dynamic input shapes.

## Model config reference

Models live in `<api-dir>/models/` as `.onnx` files. Config in `app/model.py` — `MODEL_CONFIGS` dict:

| Key | Meaning |
|---|---|
| `file` | ONNX filename in models/ dir |
| `scale` | Upscale factor (2, 4) |
| `tile` | Tile size for memory-efficient inference |
| `tile_pad` | Overlap padding to avoid edge artifacts (0 for fixed-shape models) |

## Service management

API entry point: `main.py` (uvicorn on 0.0.0.0:7860). Restart by killing the process and relaunching:

```bash
pkill -f "python3 main.py"
cd /path/to/realsrgan-api && nohup python3 main.py > /tmp/realsrgan-api.log 2>&1 &
```

See `references/ubuntu-setup.md` for the specific deployment details.

---

## Architecture

### Inputs

### Outputs

### Dependencies
_None specified_

### Data Flow

```mermaid
flowchart LR
    subgraph Inputs
    end

    subgraph Processing
        P[realsrgan-upscaling]
    end

    subgraph Outputs
    end

```


---

## Provenance

| Field | Value |
|-------|-------|
| Hermes Run ID | discovery |
| Payload Hash | 99524769924b9e283a9958f1eb77e877a736fdeb45229aacf907ed4d1555f1e2 |
| Source Path | /home/hermes/.hermes/skills/mlops/realsrgan-upscaling |
| Published At | 2026-06-08T23:56:32Z |
| Kind | tool |
| Destination | new_repo |