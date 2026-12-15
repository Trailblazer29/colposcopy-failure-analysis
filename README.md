# Why Colposcopy Models Fail Across Datasets

**Label construct, image degradation and failure detection under dataset shift**

This repository contains the code for a study of why a colposcopy image classifier that works on its development data performs poorly on images from other clinics, and whether the model can warn its users when it is likely to be wrong.

A ResNet-50 was trained on the public BUET colposcopy dataset to predict whether a case has a **Swede score of 5 or more** (a colposcopist's 0–10 rating of five visual features, used here as the high-grade label). It was then tested on held-out BUET cases and on two external datasets, AnnoCerv and IARC, under three hypotheses:

| | Hypothesis | Question |
|---|---|---|
| **H1** | Reference label | Does a model look better or worse when scored against histology (biopsy) instead of the Swede score? |
| **H2** | Image quality | Do image degradations (blur, glare, noise, …) cause specific kinds of errors? |
| **H3** | Failure detection | Can confidence or uncertainty scores identify the model's errors on new data? |

---

## Main findings

- **H1:** On the 87 IARC cases with both labels, the Swede score and histology agreed only moderately (Cohen's κ = 0.54). Whether the label changes measured performance could not be shown, because all models were close to chance on these cases (AUROC 0.45–0.63).
- **H2:** Degradations that remove fine detail (defocus, blur, downsampling) pushed predictions towards "normal". At the strongest settings, the ResNet-50's sensitivity fell from 0.38 to 0.00–0.08, while calibration metrics (ECE, Brier score) did not reveal the harm.
- **H3:** Confidence identified errors on held-out BUET cases (failure AUROC 0.71). Uncertainty measures recognized external data as different (AUROC up to 0.89), but none of nine confidence scores reliably identified errors on external data.
- **Mechanism:** the standard confidence score (maximum softmax probability) ranks missed lesions last when the decision threshold is below 0.5 (here τ = 0.455). A score centered on the threshold, |p − τ|, caught 31–57% of the missed lesions per test set at 20% referral.
- **Ceiling:** no alternative design (DINOv2, a second image, Swede features as extra targets, higher resolution, EfficientNet-B4) performed better than the original in cross-validation, which points to the data rather than the architecture as the main limit.

---

## Repository contents

Notebooks, in run order:

| # | Notebook | Content | Compute |
|---|---|---|---|
| 1 | `colposcopy_failure_analysis.ipynb` | Data audit, training (3 seeds), threshold τ, generalization, H1–H3 | T4 GPU |
| 2 | `completion_planned_analyses.ipynb` | Planned analyses from saved predictions (calibration, H3 under degradation) | CPU |
| 3 | `posthoc_model_improvement.ipynb` (follow-up) | Four alternative designs, IARC-adapted model, \|p − τ\| | T4 GPU |
| 4 | `diagnostics_label_vs_image.ipynb` (follow-up) | D1 noisy-reader simulation, D2 readability of the Swede features | GPU optional |
| 5 | `posthoc_A7_efficientnet.ipynb` (follow-up) | EfficientNet-B4 on the same folds | T4 GPU |
| 6 | `posthoc_A8_background_crop.ipynb` (follow-up) | Background-crop measurement | CPU (optional GPU section) |
| 7 | `posthoc_failure_detection_extra.ipynb` (follow-up) | Nine uncertainty scores, conformal prediction | CPU |
| 8 | `make_figures.ipynb` | All figures of the report and slides | CPU |

---

## Data

| Dataset | Use | Source | Availability |
|---|---|---|---|
| **BUET** Multi-Center Colposcopy Dataset (768 cases) | Training, validation, internal test | <https://github.com/mHealthBuet/BUET-colposcopy> | Public |
| **AnnoCerv** (100 cases, 90 used) | External test | <https://github.com/iclx/AnnoCerv> | Public |
| **IARC** Colposcopy Image Bank (197 cases used) | External test, H1 (histology) | <https://screening.iarc.fr/cervicalimagebank.php> | On request from IARC |

Notes:

- In IARC, a Swede total of **99** is a code for "not assessed" (it occurs exactly in the cases without a Lugol's iodine image), not a score. Totals outside 0–10 are treated as missing.
- In AnnoCerv, five pairs of identical images are filed under different cases. All 10 cases are excluded.

---

## Disclaimer

This is research code. It is not intended to be used for clinical decision making.
