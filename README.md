# Fanwu-long

Data Science @ **USTC** · Focus: **3D Vision · World Models · Novel View Synthesis · ML Systems**

[![Spatial-IMC 3D Showcase](https://img.shields.io/badge/Live_3D_Showcase-Spatial--IMC-0ea5e9)](https://fanwu-long.github.io/spatial-imc/)
[![Name That LLM Showcase](https://img.shields.io/badge/Showcase-Name_That_LLM-10b981)](https://fanwu-long.github.io/name-that-llm/)
[![Spatial-GGA Showcase](https://img.shields.io/badge/Video_Demo-Spatial--GGA-6366f1)](https://fanwu-long.github.io/spatial-gga/)

---

## Featured Engineering & Research Projects

| Repository | Area | Engineering Summary & Measured Results | Interactive Showcase |
|---|---|---|---|
| [**`spatial-imc`**](https://github.com/Fanwu-long/spatial-imc) | 3D Reconstruction · Feed-Forward 3D | Multi-scene 3D reconstruction combining **Depth Anything 3 (ICLR 2026)**, **CGRSB** confidence-guided spectral bisection, and Bundle Adjustment. Full **13-dataset (1,945 real images)** benchmark: **`61.15` macro IMC25** (`+9.60` vs. COLMAP, `4.2×` faster), rescues textureless `stairs` (`0.00 → 13.46`), **`-31%` peak GPU VRAM**, FastAPI `.PLY` export (`40` tests, `5/5` Spec Gate). | [3D & Video Portal](https://fanwu-long.github.io/spatial-imc/) |
| [**`name-that-llm`**](https://github.com/Fanwu-long/name-that-llm) | LLM Attribution · Kaggle Forensics | 18-class LLM authorship forensics combining multi-backbone token log-likelihoods (`Qwen3.8-27B`), damped Sinkhorn calibration, injective prompt-group DP, and zero-GPU 200k orthogonal stylometry (**`+0.0117` Gemini-4**), governed by an automated negative-result Spec Gate (`28` tests, `5/5` Spec Gate). | [Decision Portal](https://fanwu-long.github.io/name-that-llm/) |
| [**`spatial-gga`**](https://github.com/Fanwu-long/spatial-gga) | Real-Time Agents · Systems | 20 FPS non-blocking browser game agent & offline simulator harness: **`0.048 ms` P95 step latency** (`>4,000×` margin under 200 ms real-time budget), 736–827 turns/s, automatic reset and stall recovery (`15` tests). | [20 FPS Video Portal](https://fanwu-long.github.io/spatial-gga/) |
| [**`airline-satisfaction`**](https://github.com/Fanwu-long/airline-satisfaction) | Calibration · Tabular ML | **ReviewFlow**: reproducible evaluation of score calibration, conformal prediction, missingness, and annual survey transfer under fixed human-review budgets (CI-verified numbers). | [Study Index](https://github.com/Fanwu-long/airline-satisfaction/blob/main/docs/INDEX.md) |
| [**`EECS498`**](https://github.com/Fanwu-long/EECS498) | Computer Vision · Foundations | From-scratch PyTorch implementations for UMich EECS 498/598 (CNN, BN/Dropout, FCOS, Faster R-CNN, Transformers/ViT). | — |

---

## Engineering Principles

- **Leak-free evaluation & negative-result discipline:** GroupKFold / Leave-One-Dataset-Out CV, machine-checked experiment ledgers (`Spec Gate`), and documented rejection of hypotheses that fail validation.
- **Systems profiling alongside accuracy:** Measure real GPU VRAM, latency scaling, and throughput; ship installable Python packages, FastAPI services, Docker setups, and unit/contract test suites.
- **Verifiable visual artifacts:** Publish interactive browser viewers, downloadable `.PLY` files, and before/after demo videos rather than isolated tables.

## Core Stack

`Python` · `PyTorch` · `CUDA` · `COLMAP` · `Depth Anything 3` · `LightGlue` · `DINOv2` · `FastAPI` · `Docker` · `scikit-learn` · `CatBoost`
