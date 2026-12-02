# M8 — ONNX Export, Parity, and CPU Latency Addendum

## Scope

This addendum documents follow-up tests performed locally on Windows 11, using existing trained ForgeryGuard AI models. **No retraining was performed.** These are supplemental results, not replacements for the original held-out test-set evaluation.

The benchmarks used ONNX Runtime 1.32.0 with `CPUExecutionProvider`. CPU hardware was reported by Python as `Intel64 Family 6 Model 170 Stepping 4, GenuineIntel`; an exact commercial CPU model was not recorded.

## 1. M5 ResNet18UNet — ONNX export and numerical parity

The saved TorchScript model `m5_segmenter.ts` was exported to `m5_segmenter.onnx` at ONNX opset 17 (legacy TorchScript exporter). ONNX model validation succeeded. Both outputs had shape `(1, 1, 256, 256)`.

| Input | Maximum absolute difference | Mean absolute difference | `allclose` (`atol=rtol=1e-4`) |
|---|---:|---:|---|
| Seeded synthetic tensor `(1,3,256,256)` | 0.0000052452 | 0.0000005804 | True |
| Crop from held-out image `0_000000000071.tif` | 0.0000109673 | 0.0000015598 | True |

On the real-image crop, binary predictions at threshold 0.40 agreed at 100% of pixels. **Both masks were empty (zero positive pixels)**. Therefore, this demonstrates numerical agreement on the tested inputs, *not* successful tamper segmentation, agreement on positive masks, or a held-out Dice/IoU parity result. The real-image crop was made from known manipulation coordinates and was not necessarily identical to the original M5 evaluation preprocessing.

## 2. M4 YOLO11n — final post-NMS detection comparison

PyTorch `.pt` and ONNX `.onnx` variants were evaluated on five held-out forged images with the same Ultralytics prediction settings: `imgsz=640`, `conf=0.20`, `iou=0.70`, `device=cpu`. The recorded box counts and best bounding-box IoUs were:

| Image | PyTorch boxes | ONNX boxes | Best paired-box IoU |
|---|---:|---:|---:|
| `0_000000000071.tif` | 0 | 0 | N/A |
| `0_000000003764.tif` | 1 | 2 | 0.9551 |
| `0_000000004622.tif` | 1 | 1 | 0.9959 |
| `0_000000009041.tif` | 1 | 1 | 0.9028 |
| `0_000000009170.tif` | 0 | 1 | N/A |

For the three images with boxes from both models, the mean of the best matched IoUs was **0.9512**. This is **not mAP** and is not a one-to-one, full-set box matching metric. Box counts agreed on 3/5 images, including one empty-empty case. ONNX produced extra detections in two images.

For image `0_000000003764.tif`, the selected corresponding box confidences were 0.4375 (PyTorch) and 0.7679 (ONNX). These differences show that full post-NMS parity **has not been established**. Further analysis should confirm export settings (including embedded NMS, thresholds, and output interpretation), then compare outputs and mAP on the complete held-out test set.

## 3. CPU latency benchmarks

All measurements were performed locally on CPU, with **10 warm-up calls and 200 timed calls per format**, using the same single image/crop repeatedly per model. These are repeated-inference microbenchmarks, **not runs on 200 distinct test images**.

### M4 detector: end-to-end `YOLO.predict` call on `0_000000004622.tif`

| Metric | PyTorch | ONNX Runtime |
|---|---:|---:|
| Mean latency (ms) | 36.842 | 29.780 |
| Median latency (ms) | 36.188 | 29.490 |
| P95 latency (ms) | 42.704 | 32.487 |
| Calls per second (`1000/mean_ms`) | 27.143 | 33.580 |

ONNX reduced mean wall-clock time per call by approximately **19.2%** (`(36.842 - 29.780)/36.842`) and increased call throughput by approximately **23.7%** on this specific setup. The timed region encompassed the `YOLO.predict` API call, rather than only raw inference.

### M5 segmenter: model inference only, crop input `(1,3,256,256)`

| Metric | TorchScript | ONNX Runtime |
|---|---:|---:|
| Mean latency (ms) | 30.189 | 17.484 |
| Median latency (ms) | 29.848 | 17.388 |
| P95 latency (ms) | 31.903 | 19.152 |
| Calls per second (`1000/mean_ms`) | 33.125 | 57.196 |

ONNX reduced mean inference time by approximately **42.1%** and increased call throughput by approximately **72.7%** on this specific setup. **M4 and M5 timings are not directly comparable** because their timing scopes differ.

## 4. Limitations and remaining acceptance work

1. The 200 timed calls for each model reused one image, so the requirement for at least **200 different test images**, if applicable, is **not yet met**.
2. M4 post-NMS parity is incomplete: box-count and confidence disagreements were observed, and **PyTorch-vs-ONNX mAP parity has not been measured** on the full test set.
3. M5 was compared on a synthetic input and one real-image crop, but that crop yielded **empty masks** in both formats. Evaluate additional positive-output crops and, ideally, Dice/IoU parity under the original preprocessing and thresholds.
4. Hardware and software versions, preprocessing pipelines, ONNX export settings, and execution providers should be recorded in the final reproducibility package. This addendum records only the configuration observed in the collected logs.
5. The results support local CPU deployment comparisons but do not establish general performance across hardware or the complete M4+M5 pipeline.

## Evidence artifacts

- `m4_onnx_latency_benchmark.json`
- `m5_onnx_latency_benchmark.json`
- `m4_onnx_box_iou.json`
- `m5_onnx_parity_test.json`
- ONNX export artifact: `m5_segmenter.onnx` (stored locally unless separately published)

**Status:** Supplemental evidence for M8 has been produced. Instructor feedback on M8 items 14 and 15 is **partially addressed**, not fully closed pending broader evaluation and parity checks.
