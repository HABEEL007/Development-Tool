---
name: model-serving
description: Use when deploying ML models behind an API or on edge devices.
---

# Model Serving

## Rules
1. Load the model once at startup, not per request. Warm it up.
2. Wrap with FastAPI; validate inputs; set payload size limits and timeouts.
3. Export optimized formats where useful (ONNX, TensorRT, TorchScript, quantization) and verify accuracy after conversion.
4. Batch requests for GPU throughput; use async/queue for heavy inference.
5. Version models and expose the version in responses and health endpoint.
6. Monitor latency, throughput, errors, and input/output drift.
7. Containerize with pinned dependencies and CUDA/base-image compatibility.
8. Provide a fallback or graceful error when the model fails or is overloaded.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
