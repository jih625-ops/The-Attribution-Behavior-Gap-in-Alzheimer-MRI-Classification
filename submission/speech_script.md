# Speech Script — The Attribution–Behavior Gap

**Total: ~16 slides, ~10 minutes**

---

## Slide 1: Title (30 s)

Good morning/afternoon everyone. Today we'll present our project on the Attribution–Behavior Gap in Alzheimer MRI classification. Our core question is simple: when an XAI heatmap says a region matters, does the model actually rely on it? We found that the answer is often no — and we'll show why, how we tested it, and what we can do about it.

---

## Slide 2: Outline (15 s)

We'll start with motivation, walk through our experimental setup and three-stage framework, then present results from benchmarking, our texture-patch experiment, statistical analysis, and our BCF mitigation method. We'll close with key findings and limitations.

---

## Slide 3: Why This Matters (60 s)

Clinicians increasingly rely on XAI heatmaps to decide whether to trust an AI diagnosis. But prior work — XAI-TRIS, Sun et al. — found that more than 50% of attribution can land on irrelevant pixels. These benchmarks planted synthetic shortcuts and showed XAI methods ignore them. But they all stop there, using only one type of shortcut on one dataset.

We ask: is this gap a systematic property of the methods, or just an artifact of specific shortcut designs? To answer this, we formalize three hypotheses aligned with the course framework. H1: Are the explanations true? H2: Do they hold up under variation? H3: Are they useful — can we fix them?

---

## Slide 4: Three-Stage Framework (45 s)

Our framework has three stages. First, Benchmark: we plant shortcuts with known ground truth and measure the gap between what the model uses and what XAI reports. Second, Statistical Analysis: we run permutation tests to characterize whether shortcut-region attribution differs from chance, and compare three XAI methods. Third, Mitigation: we propose Behaviorally-Calibrated Fusion, or BCF, which reweights heatmaps using behavioral importance to close the gap.

---

## Slide 5: Dataset & Models (45 s)

We use the Alzheimer MRI dataset with about 40,000 images across four classes. We train a ResNet-18 from scratch and evaluate three XAI methods: Grad-CAM, Integrated Gradients, and LIME. Grad-CAM and IG run on the full 200-image pipeline; LIME is evaluated on a 50-image subset due to its higher computational cost — about 30 seconds per image.

We train three models. The clean model reaches 98.6% accuracy on unmodified data. Then we create two shortcut models: one with a white watermark — a 20-by-20 white square placed on ModerateDemented images — and one with a texture patch, which I'll explain shortly. Both shortcut models learn to rely on the planted feature for classification.

Our key metric is the gap: flip rate minus attribution fraction. A positive gap means the XAI method understates a region's behavioral importance.

---

## Slide 6: The Attribution–Behavior Gap (45 s)

Here's our first key result. The dark bars show flip rate — how much predictions change when we mask a region. The colored bars show how much attribution XAI assigns there.

Look at the peripheral region: masking it flips 65.5% of predictions, but GradCAM assigns only 19.6% of attribution there. That's a gap of 46 percentage points. This pattern is consistent — high-impact regions are systematically understated. Meanwhile, the watermark region correctly shows near-zero for both metrics in the clean model.

---

## Slide 7: Shortcut Spectrum (45 s)

To test robustness, we varied three dimensions: five positions across the image, three intensity levels from subtle gray to full white, and two shortcut appearances. This chart summarizes all combinations.

The key finding: the gap persists everywhere. It's not position-specific — moving the shortcut doesn't help. It's not intensity-dependent — at medium contrast the gap is still about 0.27. Only when the shortcut is so faint the model barely learns it does the gap vanish. And as we'll see next, it's not about visual appearance either.

---

## Slide 8: The Texture-Patch Experiment (60 s)

This is our central innovation. The natural objection to watermark experiments is: "Of course XAI ignores it — it looks nothing like brain tissue." To address this, we designed the texture-patch shortcut.

Instead of a white square, we crop a 20-by-20 patch of real brain tissue from a NonDemented donor image and paste it onto ModerateDemented images at the same position. The mean pixel intensity is 119.8 — roughly half of white. The patch is visually indistinguishable from surrounding brain tissue. If XAI methods ignore shortcuts because they look unnatural, they should detect this one.

---

## Slide 9: Texture vs Watermark Results (60 s)

Here are the results. The texture model achieves 75% accuracy — the model clearly learned the shortcut. Its flip rate is 0.46: masking the patch changes 46% of predictions.

But GradCAM assigns only 2.4% attribution to the patch region. That gives us a gap of 0.44 — nearly identical to the white watermark's gap of 0.52. The visual unnaturalness hypothesis is ruled out. The gap is not about how the shortcut looks; it's a property of how GradCAM and IG compute attributions.

---

## Slide 10: Heatmap Comparison (30 s)

This figure makes it visual. The red boxes mark where the shortcut is. Both GradCAM and Integrated Gradients focus on the brain interior and completely ignore the shortcut region — whether it's white or texture. The heatmaps look "reasonable" but are misleading about what the model actually relies on.

---

## Slide 11: Permutation Tests (60 s)

Moving to Stage 2, we use one-sided permutation tests to characterize shortcut-region attribution relative to chance. For each shortcut region, we compare its real attribution mass against 1,000 random masks of the same size — an upper-tail test asking whether attribution exceeds random.

The white watermark gets p equals 1.0 — its attribution does not exceed what a random same-size region would receive. The texture patch gets p less than 0.001 — its attribution is above random. So the methods do detect something there. But 2.4% attribution for a feature causing 46% of predictions is still a massive understatement. The methods seem to track texture similarity rather than learned importance.

Importantly, our LIME subset analysis on 50 images confirms the same pattern — all three methods understate the shortcut region. LIME assigns only 2.7% attribution to the watermark in the shortcut model, still vastly understating the 13% flip rate. Pairwise Spearman correlations show GradCAM-IG agreement at rho 0.39, but GradCAM-LIME at only 0.12 and IG-LIME at 0.05 — LIME disagrees more with gradient methods than they disagree with each other, consistent with Krishna et al.'s disagreement finding, but all three agree on the gap.

---

## Slide 12: BCF Method (60 s)

For Stage 3, we propose Behaviorally-Calibrated Fusion. The idea is simple: if we know a region's flip rate and its attribution, we can compute a correction weight. The weight is flip rate divided by consensus attribution — regions the model relies on more than XAI reports get amplified.

The results: on the clean model, BCF reduces the mean absolute error between attribution and behavior by 31.6% under split-half cross-validation. On the shortcut model, the white watermark gets amplified 59 times — from 0.1% to 7% attribution — making the hidden shortcut visible. The texture patch gets amplified 10 times. The clean model result is cross-validated: weights are computed on one half of images and applied to the other half.

---

## Slide 13: BCF Scatter Plots (30 s)

This scatter plot shows before and after. The dashed line is perfect calibration. Red circles are before BCF — clustered far from the line. Green squares are after — much closer to ideal. BCF consistently moves points toward accurate calibration across all three models.

---

## Slide 14: Key Findings (45 s)

To summarize our three findings. First, the gap is systematic — it persists across positions, intensities, and shortcut types, confirming H1 and H2. Second, it's statistically grounded — permutation tests show the white watermark does not exceed chance attribution, and even the texture patch's above-chance attribution vastly understates its behavioral role. Third, BCF partially closes the gap, with up to 31.6% reduction, confirming H3.

The practical takeaway: a normal-looking heatmap is not evidence that the model is trustworthy. Clinicians should not assume that if a heatmap looks at the right brain regions, the model is making decisions for the right reasons.

---

## Slide 15: Limitations & Future Work (30 s)

We acknowledge several limitations. We use 2D slices, not 3D volumes. Our regions are geometry-based, not atlas-derived. LIME is only on a 50-image subset due to cost. And BCF requires pre-computed flip rates, which limits real-time deployment.

Future work could extend to atlas-based segmentation, 3D models, more XAI methods like SHAP, and human evaluator studies.

---

## Slide 16: Thank You (15 s)

Thank you for your attention. All eight notebooks are fully reproducible on Google Colab. We're happy to take any questions.

---

**Total estimated time: ~10 minutes**
