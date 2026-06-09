# Ubuntu Real-ESRGAN API Deployment

## Host
- **Machine:** NVIDIA Jetson AGX Orin 64GB running JetPack 6.x / L4T (Tailscale `100.117.93.67`)
- **Path:** `/home/joe/realsrgan-api/`
- **Access:** SSH as `joe@ubuntu` over Tailscale
- **Port:** 7860 (binds `0.0.0.0`)

## Installed models
| Key | File | Scale | Tile | Pad |
|---|---|---|---|---|
| `realesrgan-x2plus` | `RealESRGAN_x2plus.onnx` | 2× | 512 | 16 |
| `realesrgan-x4plus` | `RealESRGAN_x4plus.onnx` | 4× | 64 | 0 |

**x4plus note:** ONNX model exported with fixed 64×64 input — requires tile=64, tile_pad=0. Do NOT increase tile size.

## Code structure
```
/home/joe/realsrgan-api/
├── main.py              # Entry point: uvicorn on 0.0.0.0:7860
├── client.py            # CLI client: python3 client.py in.jpg out.png <model>
├── requirements.txt     # onnxruntime, opencv-python-headless, pillow, etc.
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI app with /upscale, /upscale/base64, /models
│   └── model.py         # RealESRGANAgent + MODEL_CONFIGS + tile inference
└── models/
    ├── RealESRGAN_x2plus.onnx
    └── RealESRGAN_x4plus.onnx
```

## Restart procedure
```bash
ssh joe@ubuntu
pkill -f "python3 main.py"
cd /home/joe/realsrgan-api && nohup python3 main.py > /tmp/realsrgan-api.log 2>&1 &
# Verify:
curl -s http://localhost:7860/  # should return {"status":"ok",...}
```

## Known pitfalls
1. **x4plus tile crash** — Fixed 2025-06-02: tile=64 pad=0. If it recurs, verify ONNX model wasn't replaced with a different export.
2. **CUDA providers** — The Orin has CUDA 12.6 with TensorRT 10.3. ONNX Runtime reports as CPU because the ONNX Runtime package (`onnxruntime`) doesn't include the CUDA execution provider. Install `onnxruntime-gpu` if GPU acceleration is desired. Currently runs on CPU for RealESRGAN (acceptable for batch processing).
3. **Models load lazily** — `/` health check shows 0 models until first upscale request triggers `_get_session()`.
