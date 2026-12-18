---
name: edge-deployment
description: Use when deploying models to Jetson, Raspberry Pi, mini PCs, or other edge hardware.
---

# Edge Deployment

## Rules
1. Profile on the target device early; desktop speed does not predict edge speed.
2. Optimize the model: smaller variant (YOLO nano/small), reduced input size, INT8/FP16 quantization, ONNX/TensorRT/TFLite export.
3. Verify accuracy after every conversion or quantization step against a validation set.
4. Budget memory, power, and thermals; monitor temperature and throttling.
5. Containerize with the device-appropriate base image and pinned drivers/CUDA versions.
6. Make the device self-healing: auto-start on boot (systemd), watchdog, log rotation.
7. Support offline operation and buffered upload when the network returns.
8. Plan secure remote updates and rollback.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
