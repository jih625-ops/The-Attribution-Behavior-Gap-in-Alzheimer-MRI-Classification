# The Attribution–Behavior Gap in Alzheimer MRI Classification

Benchmark, Statistical Analysis, and Behaviorally-Calibrated Mitigation

**Course:** DSCI 498 / ECE 350: Explainable AI — Fall 2026
**Authors:** Jiahao Huang, Shuangshi Qi, Jiansong Wang

## Research Question

> For a radiologist deciding dementia severity from an MRI slice, do contrastive explanations built on Grad-CAM, Integrated Gradients, and LIME reflect what the model actually relies on? If not, can we quantify and mitigate the gap?

## Notebooks

All notebooks are self-contained and run on **Google Colab** with data on Google Drive.

| # | Notebook | Purpose | Key Outputs |
|---|----------|---------|-------------|
| 01 | `01_training.ipynb` | Train clean, watermark-shortcut, and texture-shortcut models | `model_clean.pt`, `model_shortcut.pt`, `model_texture_shortcut.pt`, `splits.json` |
| 02 | `02_brain_regions.ipynb` | Compute geometry-based brain region masks | 7 region `.npy` masks + `watermark.npy` |
| 03 | `03_behavioral_impact.ipynb` | Measure flip rates via region occlusion | `flip_rate_clean.json`, `flip_rate_shortcut.json` |
| 04 | `04_attribution.ipynb` | Generate Grad-CAM and IG heatmaps | `heatmaps_clean.npz`, `heatmaps_shortcut.npz`, `attribution_*.json` |
| 05 | `05_watermark_variations.ipynb` | Vary watermark position (5) and intensity (3) | `variation_results.json`, variation figures |
| 06 | `06_texture_patch.ipynb` | Train texture-shortcut model; measure gap for brain-tissue patch | `texture_patch.npy`, `texture_result.json`, `model_texture_shortcut.pt` |
| 07 | `07_statistical_analysis.ipynb` | Permutation tests, cross-model comparison, LIME subset analysis (N=50) | `permutation_*.json`, 7 analysis figures |
| 08 | `08_fusion.ipynb` | Behaviorally-Calibrated Fusion (BCF) mitigation | `fusion_results.json`, `calibrated_*.npz`, 3 fusion figures |

**Execution order:** Run sequentially (01 → 08). Each notebook reads from the shared `runs/` directory on Google Drive.

## Setup

1. Upload the [Alzheimer MRI Dataset](https://www.kaggle.com/datasets/azminur2856/alzheimer-mri-dataset/data) to Google Drive at:
   ```
   /content/drive/MyDrive/ECE 350 Project/Data/
   ```
2. Each notebook auto-installs dependencies (`grad-cam`, `captum`, `lime`) and mounts Google Drive.
3. No external `src/` modules required — all utilities are inlined.

## Run Outputs

All outputs are saved to `runs/` on Google Drive:

```
runs/
├── 01_training/        model weights, training logs, splits.json
├── 02_regions/         brain region masks (.npy)
├── 03_behavioral/      flip rate JSON files
├── 04_attribution/     heatmaps (.npz) and attribution summaries
├── 05_variations/      watermark variation results
├── 06_texture/         texture patch, model, and results
├── 07_analysis/        permutation tests, figures
└── 08_fusion/          BCF results, calibrated heatmaps, figures
```

## Key Results

| Metric | Value |
|--------|-------|
| Clean model accuracy | 98.58% |
| Shortcut (white) accuracy | 74.03% |
| Shortcut (texture) accuracy | 75.00% |
| Peripheral region gap (clean) | +0.459 |
| Texture-patch gap | +0.436 |
| BCF gap reduction (clean, CV) | 31.6% |
| Watermark BCF amplification | 59x |
| Texture BCF amplification | 10x |
| Permutation p-value (white) | 1.000 |
| Permutation p-value (texture) | <0.001 |

## XAI Methods

- **Grad-CAM** (layer4[-1], pytorch-grad-cam) — full 200-image pipeline
- **Integrated Gradients** (16 steps, Captum) — full 200-image pipeline
- **LIME** (200 perturbations, SLIC superpixels) — 50-image subset for method-agreement analysis (~30s/image on T4). Confirms the same gap pattern; Spearman correlations: GC–IG ρ=0.39, GC–LIME ρ=0.12, IG–LIME ρ=0.05.

## License

Academic use only (ECE 350 / DSCI 498, Fall 2026).
