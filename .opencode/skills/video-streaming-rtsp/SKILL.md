---
name: video-streaming-rtsp
description: Use when ingesting or serving video: RTSP/IP cameras, FFmpeg, WebRTC/HLS, frame pipelines.
---

# Video Streaming Rtsp

## Rules
1. Read streams in a dedicated thread/process with a small bounded queue; drop old frames to keep latency low.
2. Reconnect automatically with backoff when a stream drops; detect stalled streams with a watchdog.
3. Prefer TCP transport for RTSP reliability; set open and read timeouts.
4. Use FFmpeg/GStreamer with hardware decoding (NVDEC, VAAPI) when available.
5. Decode once and share frames across consumers; do not open the same camera multiple times.
6. Serve to browsers via HLS or WebRTC; avoid raw MJPEG for many viewers.
7. Never put camera credentials in logs or URLs shown to users; store them encrypted.
8. Record health metrics per camera: FPS, latency, dropped frames, last frame time.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
