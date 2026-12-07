# Decision Log

DSCI 498 / ECE 350: Explainable AI — Fall 2026
Project: The Attribution–Behavior Gap in Alzheimer MRI Classification
Authors: Jiahao Huang, Shuangshi Qi, Jiansong Wang

---

## 1. Choice of Dataset

**Decision:** Use the Kaggle Alzheimer MRI Preprocessed Dataset (~40k images, 4 classes).

**Alternatives considered:**
- ADNI (Alzheimer's Disease Neuroimaging Initiative): higher quality but requires data-use agreement and longer access timeline.
- OASIS: smaller dataset, fewer severity classes.

**Rationale:** The Kaggle dataset is freely available, balanced across four severity levels, and large enough for reliable training and evaluation. The pre-processing (skull-stripped axial slices) simplifies the pipeline so we can focus on explanation quality rather than image preprocessing.

**Outcome:** The dataset worked well. The clean model reached 98.58% accuracy. The class imbalance (ModerateDemented is smallest) makes it a natural target for shortcut injection.

---

## 2. Choice of Model Architecture

**Decision:** ResNet-18 pretrained on ImageNet, fine-tuned with final FC layer replaced.

**Alternatives considered:**
- VGG-16: compatible with Grad-CAM but slower and more memory-intensive.
- EfficientNet: better accuracy-efficiency trade-off but less standard for XAI studies.
- Training from scratch: would require more data and epochs.

**Rationale:** ResNet-18 is the most common backbone in XAI literature, making our results comparable. ImageNet pretraining provides good feature extraction even for greyscale medical images (via 3-channel conversion). AdamW with lr=1e-4, 5 epochs is sufficient.

**Outcome:** Clean model: 98.58%. Shortcut (white): 74.03%. Shortcut (texture): 75.00%. All models converge reliably in 5 epochs.

---

## 3. Watermark Design (Ground-Truth Shortcut)

**Decision:** 20x20 white square at offset (6, 6) from top-left corner, applied only to ModerateDemented training images.

**Alternatives considered:**
- Smaller watermark (5x5): might not be learned reliably.
- Full-image texture change: harder to localize in heatmaps.
- Watermark on a non-corner position: less clearly "outside the brain."
- Multiple target classes: more complex analysis.

**Rationale:** A corner watermark is clearly outside the brain region, making it easy to verify whether explanations highlight it. The 20x20 size (0.8% of image area) is small enough to be non-obvious but large enough for reliable Grad-CAM detection. ModerateDemented was chosen as the target class because it has the smallest representation.

**Outcome:** The shortcut was learned strongly. The watermark flip rate is 0.130 (13% of predictions change when watermark is removed). XAI methods assign only ~0.1% attribution to the watermark region — a 130x understatement.

---

## 4. Texture-Patch Shortcut Design

**Decision:** Replace the white watermark with a 20x20 crop of real brain tissue from a NonDemented donor image, at the same position (6,6).

**Alternatives considered:**
- Gaussian noise patch: unrealistic, same objection as white.
- Random brain region: would vary by image, harder to control.
- Gradient fill: still visually distinguishable from brain tissue.

**Rationale:** The key objection to the watermark experiment is "XAI ignores it because it looks nothing like brain tissue." A texture patch with mean intensity 119.8 (vs 255 white) is visually indistinguishable from surrounding tissue. If the gap persists, the visual-unnaturalness hypothesis is ruled out.

**Outcome:** Texture-shortcut model: 75.00% accuracy, flip rate 0.460. GradCAM attribution: 2.4%. Gap: 0.436 — nearly identical to the white watermark gap. The hypothesis is ruled out.

---

## 5. Explanation Principle

**Decision:** Contrastive explanation (Lipton): "Why P rather than Q?"

**Alternatives considered:**
- Simplicity (Lombrozo): cite fewer causes. Would sacrifice detail.
- Prototype (Rosch): compare to typical cases. Less suitable for pixel-level analysis.
- Conversational (Hilton): interactive follow-up. Not feasible in batch experiments.

**Rationale:** Contrastive framing aligns naturally with the classifier's output. Grad-CAM and IG already compute class-specific attributions, making "why class P instead of Q" the natural evaluation frame.

**Outcome:** The contrastive frame works well. The gap metric (flip_rate - attribution) directly measures whether the explanation's "because of region R" claim matches the model's actual reliance on R.

---

## 6. Brain Region Definition

**Decision:** Geometry-based spatial partitioning (7 regions: central, frontal, occipital, parietal, temporal_L, temporal_R, peripheral).

**Alternatives considered:**
- Atlas-based segmentation (MNI, AAL): anatomically precise but requires registration.
- Superpixel segmentation (SLIC): data-driven but not anatomically meaningful.
- Fixed-intensity background threshold (t=30): **failed** — see Decision 10.

**Rationale:** Geometry-based regions provide systematic spatial samples without requiring atlas registration. The regions are defined relative to the brain mask (erosion-based peripheral, centroid-based spatial splits), making them robust across images.

**Outcome:** The 7-region partitioning captures the gap effectively. Peripheral region shows the largest gap (+0.459), central and parietal are understated, temporal and occipital are slightly overstated. The watermark/texture-patch region is defined separately.

---

## 7. Behavioral Metric: Flip Rate via Occlusion

**Decision:** Use flip rate (fraction of predictions that change when a region is masked with the image mean) as the behavioral-importance metric.

**Alternatives considered:**
- Logit change: more continuous but harder to interpret.
- Accuracy drop: requires ground truth, conflates correctness with reliance.
- Insertion/deletion curves: requires many forward passes per image.

**Rationale:** Flip rate is intuitive ("how often does removing this region change the model's mind?") and directly comparable to attribution fraction. Mean-fill occlusion preserves image statistics better than zero-fill.

**Outcome:** Flip rate reveals clear behavioral patterns: peripheral (0.655), parietal (0.300), central (0.210) for the clean model. Watermark (0.130) and texture patch (0.460) show strong behavioral reliance that XAI methods miss.

---

## 8. LIME Exclusion from Large-Scale Experiments

**Decision:** Exclude LIME from the main experimental pipeline (NB 03-06, 08). Include LIME only in the method-comparison analysis (NB 07).

**Alternatives considered:**
- Running LIME on all experiments with reduced perturbation count.
- Using kernel SHAP as a faster alternative.

**Rationale:** LIME with 200 perturbations takes ~30 seconds per image on GPU. The behavioral-impact (NB 03) and attribution (NB 04) notebooks evaluate 200 images each; at 30s each, LIME would add ~100 minutes per notebook. Grad-CAM (<1s) and IG (~2s) were fast enough for the full matrix. LIME is included in NB 07 on a 50-image subset to satisfy the "at least 3 methods" requirement and report method disagreement.

**Outcome:** LIME results on the subset are consistent with GC and IG: all three methods understate the shortcut region. LIME shows similar attribution mass in the watermark region. The key disagreement is in attribution distribution across brain regions.

---

## 9. BCF Consensus: GC+IG Average

**Decision:** Use pixel-wise average of Grad-CAM and IG as the consensus heatmap for BCF calibration.

**Alternatives considered:**
- Weighted average based on method faithfulness scores.
- Geometric mean (penalizes disagreement more).
- Include LIME in consensus (3-method average).

**Rationale:** Simple averaging treats both methods equally, is easy to interpret, and avoids introducing hyperparameters. Both methods are normalized to sum=1 before averaging. Including LIME was considered but excluded because LIME's superpixel-based output has fundamentally different spatial resolution.

**Outcome:** The consensus inherits the same gap as individual methods (mean gap 0.1247 across regions). BCF calibration reduces this to 0.0853 (31.6% reduction, cross-validated).

---

## 10. Failed: Background Intensity Threshold

**Decision (abandoned):** Use intensity threshold t=30 to separate brain foreground from background.

**What happened:** The pre-processed MRI images have uniformly low intensities. Threshold 30 classified the entire image as background (100% coverage), producing a trivially uninformative analysis and a runtime error (empty array in `np.percentile`).

**What we did instead:** Switched to geometry-based brain-region partitioning using morphological erosion for the peripheral region and centroid-based spatial splits.

---

## 11. Notebook Architecture: Self-Contained vs. Shared Module

**Decision:** Each notebook inlines all needed functions; no shared `src/` module.

**Alternatives considered:**
- Shared `src/` package imported by each notebook.
- Separate Python scripts called from notebooks.

**Rationale:** Google Colab makes it cumbersome to import from custom packages on Drive. Self-contained notebooks can be run independently in any order (after 01) without module installation or path setup.

**Outcome:** Some code duplication (~200 lines of shared utilities per notebook), but notebooks are portable and easy to review individually. The shared utility block is identical across all notebooks.

---

## 12. Cross-Validation Strategy for BCF

**Decision:** Split-half cross-validation (100/100 images per fold).

**Alternatives considered:**
- 5-fold or 10-fold CV: more stable estimates but slower.
- Leave-one-out: too expensive with 200 images.
- No CV (train and evaluate on same data): overfits calibration weights.

**Rationale:** Split-half is simple, interpretable, and provides honest out-of-sample evaluation. With 200 images and 7+1 regions, the calibration weights are stable (each region's weight is computed from 100 images).

**Outcome:** CV gap reduction (31.6%) is similar to the full-data result, confirming that BCF generalizes.
