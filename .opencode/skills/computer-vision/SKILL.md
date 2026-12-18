---
name: computer-vision
description: Use when building CV pipelines with OpenCV, YOLO, tracking, face recognition, or counting systems.
---

# Computer Vision

## Rules
1. Structure pipeline stages explicitly: capture, preprocess, detect, track, post-process, output. Keep each stage swappable and testable.
2. Mind color order: OpenCV is BGR, most models expect RGB. Convert deliberately.
3. Always release resources (`cap.release()`, `cv2.destroyAllWindows()`) and handle failed frame reads.
4. Resize/letterbox to model input size; keep original coordinates for mapping boxes back.
5. Tune confidence and NMS thresholds on real data from the target camera, not defaults.
6. Tracking (ByteTrack/DeepSORT): use stable IDs; for counting use line-crossing with direction and de-duplication per track id.
7. Run detection on every Nth frame or smaller resolution if FPS is too low; use GPU and batch where possible.
8. Handle lighting, occlusion, and camera angle in evaluation; report precision, recall, and mAP on a held-out set.
9. Face/biometric data: encrypt embeddings at rest, minimize retention, and follow consent requirements.
10. Process RTSP streams in a separate thread with a bounded frame queue to avoid latency buildup.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
