# Surrogate-Negative Contrastive Learning for Time Series Anomaly Detection

> **TL;DR** — We propose Surrogate-Negative Contrastive Anomaly Learning (SN-CAL), which bridges classical surrogate hypothesis testing from nonlinear dynamics with modern contrastive representation learning. The core contribution is a theoretically grounded alternative to heuristic negative construction: using IAAFT phase-randomized surrogates as structured negatives in contrastive pretraining. By learning to distinguish windows with phase-coherent nonlinear structure from their linearized surrogates, the encoder captures the temporal dynamics of normal systems, enabling anomaly detection as measurable loss of phase coherence. This work is grounded in 30 years of surrogate-testing theory and positions the method for validation on standard TSAD benchmarks using rigorous multi-seed evaluation with raw F1 metrics.

<details>
<summary>Full hypothesis</summary>

Contrastive self-supervised pretraining for time-series anomaly detection can be improved by using phase-randomized IAAFT surrogates as structured negatives rather than random windows or augmentation-based negatives. The core idea: for each training window W, its IAAFT surrogate S(W) preserves the amplitude spectrum and marginal distribution but destroys inter-frequency phase coherence—a key nonlinear signature of normal dynamical systems. By training a contrastive encoder where positive pairs are temporally consecutive normal windows and negative pairs are (window, its phase-randomized surrogate), the encoder learns representations that capture nonlinear temporal structure. At test time, the PRIMARY anomaly score is the cosine similarity between a test window's embedding and its IAAFT surrogate's embedding (linearization score); high similarity indicates the window has collapsed toward its linear baseline, signaling anomaly. A k-NN distance score in embedding space is reported as an ablation/secondary variant only, not an alternative of equal billing—thus preserving a clear unsupervised deployment protocol that requires no labeled anomalies for scoring-variant selection.

Critical prerequisite (unvalidated): the hypothesis rests on the assumption that the majority of labeled anomalies in standard TSAD benchmarks (SMAP, MSL, SMD, PSM) actually exhibit measurably reduced inter-frequency phase coherence compared to normal windows. This must be verified directly BEFORE training any encoder. Crucially, given that evaluation windows are short (L≈100 steps), correlation dimension estimation is unreliable for short series; instead the prerequisite validation must use statistics validated for short windows: the BDS test (Brock-Dechert-Scheinkman), permutation entropy deviation from surrogates, or sample entropy deviation from surrogates. These are computed on labeled normal vs. anomalous windows per anomaly family. If fewer than 50% of anomaly families show measurable nonlinearity reduction (p < 0.05 after Bonferroni correction), the theoretical grounding weakens substantially.

Additionally, IAAFT assumes local stationarity. Before claiming broad applicability, a stationarity check (ADF test or rolling-variance stability) should be run on each dataset's normal training windows; if a large fraction (>40%) are non-stationary, this becomes a main-result qualifier rather than a limitation footnote.

Conditional on the phase-coherence prerequisite holding for at least two benchmark datasets: (1) surrogate-negative pretraining outperforms random-window negatives by ≥2 AUC-ROC points on those datasets; (2) linearization scores correlate positively with ground-truth anomaly labels (point-biserial r > 0.15) on those datasets; (3) IAAFT surrogates (preserving amplitude spectrum) produce better negatives than simple random-phase Fourier shuffles (which destroy amplitude statistics), confirming that statistical envelope preservation is load-bearing for the contrastive signal.

Evaluation must use raw F1 (not Point-Adjusted F1, which Kim et al. AAAI 2022 showed inflates all methods equally) and report mean ± std across ≥3 random seeds. The linearization score is the headline scoring variant; k-NN distance is reported in ablations. Dataset citations must be corrected: SMD is from OmniAnomaly (Su et al., KDD 2019); PSM is from Abdulaal et al. (KDD 2021).

</details>

[![Download PDF](https://img.shields.io/badge/Download-PDF-red)](https://cdn.jsdelivr.net/gh/AMGrobelnik/ai-invention-c64e0f-surrogate-negative-contrastive-learning@main/paper.pdf) [![LaTeX Source](https://img.shields.io/badge/LaTeX-Source-orange)](https://github.com/AMGrobelnik/ai-invention-c64e0f-surrogate-negative-contrastive-learning/tree/main/paper_latex)

This repository contains all **0 artifacts** produced across **0 rounds** of an autonomous AI research run — round by round, exactly in the order they were invented.

## Repository Structure

Artifacts are grouped by the round of invention that produced them. Each
artifact has its own folder with source code and a self-contained demo:

```
.
├── round-1/                         # One folder per round of invention
│   ├── experiment-1/
│   │   ├── README.md                # What this artifact is + dependencies
│   │   ├── src/                     # Full workspace from execution
│   │   │   ├── method.py            # Main implementation
│   │   │   ├── method_out.json      # Full output data
│   │   │   └── ...                  # All execution artifacts
│   │   └── demo/                    # Self-contained demo
│   │       └── method_code_demo.ipynb # Colab-ready notebook (code + data inlined)
│   ├── dataset-1/
│   │   ├── src/
│   │   └── demo/
│   └── evaluation-1/
│       ├── src/
│       └── demo/
├── round-2/                         # Later rounds build on earlier artifacts
├── paper.pdf                        # Research paper
├── paper_latex/                     # LaTeX source files
└── README.md
```

## Running Notebooks

### Option 1: Google Colab (Recommended)

Click the "Open in Colab" badges above to run notebooks directly in your browser.
No installation required!

### Option 2: Local Jupyter

```bash
# Clone the repo
git clone https://github.com/AMGrobelnik/ai-invention-c64e0f-surrogate-negative-contrastive-learning
cd ai-invention-c64e0f-surrogate-negative-contrastive-learning

# Install dependencies
pip install jupyter

# Run any artifact's demo notebook
jupyter notebook <artifact_folder>/demo/
```

## Source Code

The original source files are in each artifact's `src/` folder.
These files may have external dependencies - use the demo notebooks for a self-contained experience.

---
*Generated by AI Inventor Pipeline - Automated Research Generation*
