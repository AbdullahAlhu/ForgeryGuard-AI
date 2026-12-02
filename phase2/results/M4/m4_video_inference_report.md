### M4 — Video Inference and FPS Evaluation

We evaluated the trained YOLO11n detector on a short synthetic copy-move video using the local Windows environment.

The video contained 72 frames. Inference was performed at an input size of 640 pixels with a confidence threshold of 0.20.

**Results:**
- Total processed frames: 72
- Total processing time: 2.445 seconds
- Processing throughput: 29.452 FPS
- Total detections: 0

The processing time included frame handling, model inference, visualization, and output video writing. Model initialization and warm-up were excluded.

The experiment confirmed that the trained detector can process a video sequence. However, it failed to identify the manipulated content in this example.

This experiment measures the M4 detector only, not the complete M4–M5 pipeline. The reported FPS is specific to the local execution environment and should not be generalized to other hardware.
