# CPU-Only Defect Detection on MVTec AD — PaDiM & PatchCore (Training-Free, Reproducible)

> Production-grade anomaly detection pipeline that runs **entirely on CPU**, compares **PaDiM** and **PatchCore** end-to-end on **MVTec AD**, and ships with clean metrics, overlays, and visual dashboards. Zero backprop, zero drama — just strong features, solid math, and interview-ready evidence.

## What this repo delivers
- **Two SOTA, training-free methods**:  
  - **PaDiM** — per-location Gaussian modeling with Mahalanobis scoring (pixel-level maps + image scores).  
  - **PatchCore** — memory bank of normal patch features with k-NN anomaly scoring (image scores).
- **CPU-first design**: ResNet-50 (ImageNet) as a frozen feature extractor; PCA + coreset thinning for PatchCore; channel selection for PaDiM.
- **Clean evaluation**: Image-level **AUROC/AUPRC/Best-F1/Youden-J** + **Pixel AUROC** (for PaDiM).
- **Artifacts that “show, not tell”**:  
  - Overlays (input • heatmap • overlay • GT) per category.  
  - Side-by-side **PaDiM vs PatchCore** composites.  
  - Delta charts (PatchCore − PaDiM), per-category leaderboards, macro means, scatter plots.
- **Reproducible notebooks** (phase-wise) with deterministic seeds and paste-ready fix instructions.
- **(Optional) Diagnostic supervised head** (frozen features + Logistic Regression) to demonstrate separability — not used for official MVTec reporting.

## Why it stands out
- **Interview-proof**: clear reasoning, metrics, and visuals; explains *why* training-free methods work on CPU.  
- **Engineering rigor**: strict dataset audit, seeded randomness, consistent transforms, and per-category reporting.  
- **Visual storytelling**: comparison charts + composite images + HTML galleries that make results obvious at a glance.

## Results (snapshot)
- Strong per-category image AUROC (e.g., **leather ≈ 1.00** with both approaches).  
- PatchCore often wins at **image-level AUROC**, while PaDiM provides **better localization** (Pixel AUROC).  
- See:
  - `outputs/metrics/padim_metrics.csv`  
  - `outputs/metrics/patchcore_metrics.csv`  
  - `outputs/metrics/best_model_by_category.csv` (winner per category)  
  - `outputs/figures_summary/` (delta bars, scatter, pixel-AUROC)  
  - `outputs/figures/` & `outputs/figures_patchcore/` (overlays)  
  - `outputs/figures_summary/comparisons_gallery.html` (side-by-side composites)

## Dataset
- **MVTec Anomaly Detection (MVTec AD)** — 15 categories (textures + objects).  
- Assumes the standard layout: `data/<category>/{train,test}/...` with masks under `ground_truth/`.

## Tech stack
- **PyTorch**, **torchvision**, **scikit-learn**, **matplotlib** (no seaborn).  
- ResNet-50 features; PCA (randomized SVD); k-center greedy coreset; Mahalanobis scoring.

## Repo status
- ✅ Phase 1–6 complete: data audit, PaDiM, PatchCore, supervised diagnostic, leaderboard & visuals.  
- 🔜 Phase 7 (optional): minimal **Streamlit** demo for live anomaly maps + score histograms.

---
