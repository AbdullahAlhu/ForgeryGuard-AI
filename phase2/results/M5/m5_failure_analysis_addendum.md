# M5 Segmentation — Quantitative Failure Analysis Addendum

## Evaluation scope

This analysis uses `per_crop_dice.csv` from the archived Phase 2 test run. It contains 2,728 unique source groups, each evaluated on a 256 × 256 crop taken from its reference bounding box. The reported statistics describe **reference-crop segmentation**, not the complete deployed detector–segmenter pipeline. The binary mask threshold for this run was 0.40.

## Complete test-crop Dice distribution

| Statistic | Value |
|---|---:|
| Evaluated test crops | 2,728 |
| Mean Dice | 0.880575 |
| Median Dice | 0.923617 |
| Standard deviation | 0.139867 |
| Dice = 0 | 18 (0.660%) |
| 0 < Dice < 0.25 | 20 (0.733%) |
| 0.25 ≤ Dice < 0.50 | 41 (1.503%) |
| 0.50 ≤ Dice < 0.75 | 146 (5.352%) |
| Dice < 0.50, total | 79 (2.896%) |
| Dice < 0.75, total | 225 (8.248%) |
| Minimum / maximum Dice | 0.000000 / 0.988610 |

The 18 zero-Dice cases are identified by source_group IDs: `000000130402`, `000000431177`, `000000448843`, `000000577240`, `000000164105`, `000000052516`, `000000466583`, `000000154816`, `000000291839`, `000000266676`, `000000451016`, `000000192091`, `000000131299`, `000000219385`, `000000153167`, `000000470893`, `000000463055`, and `000000447456`.

## Specific visually inspected failure: `000000134639`

The saved worst-case gallery shows a crop with a non-empty, approximately rounded but irregular ground-truth mask. Its probability map displays a weak spatial response in the broad region of interest, whereas the thresholded binary prediction is entirely black. The resulting Dice is 0.000. Thus, at the selected operating threshold, the model failed to label any foreground pixels in this reference crop. This is a descriptive interpretation of the displayed images; the gallery does not provide numerical pixel probabilities, so it cannot establish the exact margin below threshold.

The originally documented case `000000130402` independently has Dice = 0.000 in the per-crop CSV. Its image-level behavior should not be inferred from the gallery of `000000134639` without inspecting its own saved crop, mask, and prediction.

## Interpretation, limitations, and next measurements

The CSV allows a **quantitative severity breakdown by Dice**, but contains no mask area, object class, image contrast, copy-source distance, boundary complexity, or foreground-confidence fields. Therefore, these results **do not demonstrate causal counts** for small regions, irregular boundaries, or low-contrast edits. These remain hypotheses requiring further measurements from the saved ground-truth masks and predictions.

The strong reference-crop average also should not be presented as end-to-end performance. If the detector fails to propose a correct region, the segmentation module cannot recover it in the deployed serial pipeline. Evaluating Dice/IoU on detector proposals, including missing detections as zero and optionally reconstructing full-image masks, is a separate experiment and remains outstanding.

### Proposed evidence-based follow-up (without retraining)

If saved masks and outputs are accessible, measure ground-truth area, boundary complexity and image contrast for each test crop, then cross-tabulate these attributes against `Dice = 0`, `Dice < 0.50`, and `Dice ≥ 0.50`. Report sample counts and representative overlays. This requires data processing/inference only if outputs are absent; no model training is required.

**Provenance:** Archived `per_crop_dice.csv` (2,728 rows); saved M5 worst-case gallery. No new model training or inference was run for this addendum.
