### M5 — Detailed Failure Case Analysis

We visually inspected the 12 worst segmentation cases displayed in the failure gallery. All 12 had a Dice score of 0.000 and an empty predicted binary mask despite having non-empty ground-truth masks.

For example, case `000000134639` contains a substantial manipulated region with an irregular boundary. The probability map shows a weak spatial response, but the final binary prediction contains no positive pixels at the selected threshold of 0.40.

This demonstrates a complete segmentation failure for this reference crop. Similar empty-mask predictions are observed for other manipulation shapes in the gallery.

The qualitative evidence suggests that low predicted probabilities may contribute to these failures. However, the gallery alone cannot establish whether region size, contrast, or boundary complexity caused them.

These findings motivate quantitative analysis of prediction confidence, region size, and mask geometry across the complete test set.
