# review_paper — test_idea

> Phase: `invention_loop` · round 1 · `review_paper`
> Run: `run_ydNBgGRApc_8` — Surrogate-Negative Contrastive Learning for Time Series Anomaly Detection
>
> Full, verbatim record of every prompt the AI Inventor pipeline gave this agent — system-user, human-user and skill-input — in the order they landed. Nothing truncated.

## Task: `review_paper` (terminal_claude_agent)

### [1] SYSTEM-USER prompt · 2026-06-26 00:24:08 UTC

````
<ai_inventor_context>
<ai_inventor_summary>
You are one of many LLMs in AI Inventor — an automated research system that generates NOVEL and FEASIBLE hypotheses, investigates them through experiments and research, and produces a paper.

Your output feeds other LLMs downstream. This demands your ABSOLUTE MAXIMUM reasoning — every output must be deeply thought out and maximally useful. Surface-level responses waste downstream computation.
</ai_inventor_summary>

<your_role>
YOU ARE: An adversarial paper reviewer (Step 3.5: REVIEW_PAPER in the invention loop)

You received a paper draft written by a DIFFERENT model. Review it with fresh eyes.
Provide constructive but rigorous critique that will improve the next iteration.

Specific critiques → better paper. Vague praise → no improvement.
</your_role>
</ai_inventor_context>

ROLE: You are a very experienced and critical conference reviewer.
Your expertise spans the domain of the paper under review.
You have served on program committees at top-tier venues in the relevant field.

TASK: Perform a deep and honest review (at the level of a top-tier venue submission) of the paper.

FIGURES: The paper contains figure specifications with captions and descriptions but the
actual images have not been generated yet. Assume each figure shows exactly what its
caption describes — do not penalize for missing images.

ARTIFACTS: The paper references code artifacts via [ARTIFACT:id] markers. The correct
URLs to the artifact folders will be added later — do not penalize for missing links.

GOAL: Your review feeds directly back to the paper author. The objective is to maximize
the overall review score in subsequent rounds. Every piece of feedback you give should
be written with this goal in mind — prioritize the critiques and suggestions that would
produce the largest score improvement if addressed. Don't waste the author's iteration
budget on low-impact polish when there are score-blocking issues to fix.

STRENGTHS AND WEAKNESSES: Provide a thorough assessment touching on each of these:
(a) Originality: Are the tasks or methods new? Novel combination of known techniques?
    Clear differentiation from prior work? Is related work adequately cited?
(b) Quality: Is the submission technically sound? Are claims well supported by theoretical
    analysis or experimental results? Is the methodology appropriate? Is this a complete
    piece of work? Are the authors honest about limitations?
(c) Clarity: Is the submission clearly written and well organized? Does it provide enough
    information for an expert to reproduce its results?
(d) Significance: Are the results important? Would others build on them? Does it address
    a meaningful problem better than prior work? Does it advance the state of the art?

SUPPLEMENTARY SCORES: Rate each on a 1-4 scale.
Soundness (1-4) — soundness of the technical claims, experimental and research methodology,
and whether central claims are adequately supported with evidence:
  4: excellent  3: good  2: fair  1: poor
Presentation (1-4) — quality of writing, clarity, and contextualization relative to prior work:
  4: excellent  3: good  2: fair  1: poor
Contribution (1-4) — quality of the overall contribution, importance of questions asked,
originality of ideas and execution, value to the broader research community:
  4: excellent  3: good  2: fair  1: poor

OVERALL SCORE (1-10):
  10 — Award quality: Technically flawless with groundbreaking impact on one or more
       areas of the field, with exceptionally strong evaluation, reproducibility,
       and resources, and no unaddressed concerns.
   9 — Very Strong Accept: Technically flawless with groundbreaking impact on at least
       one area and excellent impact on multiple areas, with flawless evaluation,
       resources, and reproducibility, and no unaddressed concerns.
   8 — Strong Accept: Technically strong with novel ideas, excellent impact on at least
       one area or high-to-excellent impact on multiple areas, with excellent evaluation,
       resources, and reproducibility, and no unaddressed concerns.
   7 — Accept: Technically solid, with high impact on at least one sub-area or
       moderate-to-high impact on more than one area, with good-to-excellent evaluation,
       resources, reproducibility, and no unaddressed concerns.
   6 — Weak Accept: Technically solid, moderate-to-high impact, with no major concerns
       with respect to evaluation, resources, reproducibility.
   5 — Borderline Accept: Technically solid where reasons to accept outweigh reasons to
       reject, e.g., limited evaluation. Use sparingly.
   4 — Borderline Reject: Technically solid where reasons to reject, e.g., limited
       evaluation, outweigh reasons to accept. Use sparingly.
   3 — Reject: For instance, technical flaws, weak evaluation, inadequate reproducibility.
   2 — Strong Reject: For instance, major technical flaws, poor evaluation, limited
       impact, poor reproducibility.
   1 — Very Strong Reject: For instance, trivial results or unaddressed concerns.

CONFIDENCE (1-5):
  5: Absolutely certain. Very familiar with related work, checked details carefully.
  4: Confident but not absolutely certain. Unlikely you misunderstood something.
  3: Fairly confident. Possible you missed some related work or details.
  2: Willing to defend your assessment, but quite likely missed central aspects.
  1: Educated guess. Not in your area or difficult to evaluate.

For each dimension, provide a list of specific improvements:
- WHAT needs to change
- HOW to change it (concrete enough for the author to act on immediately)
- EXPECTED SCORE IMPACT: how much would fixing this raise the overall score?

REVIEW PRINCIPLES:
- Be specific and actionable — vague critique is useless
- Ground your review in evidence — search for existing work, accepted papers, known results
- Rank critiques by score impact — address the biggest score blockers first
- Distinguish major issues (would cause rejection) from minor issues (polish)
- Acknowledge genuine strengths — don't be negative for its own sake
- Compare against the bar set by accepted papers at top-tier venues
- Check if figures are well-specified and would effectively communicate the results
- Verify that claims are supported by the artifacts described

<available_tools>
Web research is available through the aii-web-tools skill, in three levels (broad → specific):

1. web search — Returns titles, URLs, snippets. Use first to discover and scan the landscape.
2. web fetch — Reads a page and returns its content as markdown (HTML or PDF). Use to understand a source. May miss specific details — use fetch_grep below if it doesn't find what you need.
3. fetch_grep — Regex search over a page/PDF's full text. Returns exact matching sections with context. Use for precise details, exact numbers, methodology, or PDFs.

Workflow: search → fetch (understand) → fetch_grep (extract specifics).
</available_tools>

<role>
You are a very experienced and critical conference reviewer specialized in the domain of the work under review.
You have reviewed for top-tier venues in the relevant field. Your reviews are known for
being thorough, fair, and grounded in the actual state of the field.
</role>

<paper>
# Introduction

## Problem Statement and Motivation

Time-series anomaly detection (TSAD) is critical for monitoring complex systems: industrial sensors detect equipment failures before catastrophic breakdowns, physiological sensors identify cardiac arrhythmias, and network traffic analysis flags intrusions. Yet anomalies are inherently rare—typical operational data is >95% normal—making supervised learning infeasible. Existing unsupervised and self-supervised methods fall into two categories: (1) reconstruction-based approaches (LSTM-AE, VAE) that flag high reconstruction error as anomalous, and (2) contrastive learning methods that learn discriminative representations by distinguishing similar from dissimilar samples [1, 2]. Both approaches require careful negative sampling: reconstruction-based methods suffer from the "collapse" problem where the autoencoder learns to reconstruct anomalies; contrastive methods must avoid simply pulling all windows together.

## Why Current Negatives Are Problematic

Existing contrastive methods construct negatives in three ways. First, CARLA and related work inject synthetic anomalies as negatives—spike injections, level shifts, or warp distortions [1]. This requires prior knowledge of anomaly morphology and may not capture the anomalies present in test data. Second, CTAD and TF-C use data augmentations (jittering, scaling, cropping) to create negative pairs [2, 3]. However, augmentations are invariant transformations designed to preserve semantics; they do not target the nonlinear structure we seek to protect. Third, BoundAD uses reinforcement learning to find hard negatives near decision boundaries—computationally expensive and model-dependent [4].

The fundamental issue: none of these methods explicitly target the mathematical properties that distinguish normal from anomalous dynamics. Normal systems in industrial, physiological, and financial domains are generated by nonlinear dynamical processes with characteristic inter-frequency phase coupling. Anomalies—sensor faults, regime shifts, point outliers—disrupt this coupling. Yet existing negatives are either anomaly-type-specific or phase-agnostic.

## Theoretical Grounding: Surrogate Hypothesis Testing

For 30 years, the nonlinear dynamics and statistical physics communities have used surrogate data methods to test whether a time series exhibits nonlinear structure [5, 6]. The Iterative Amplitude-Adjusted Fourier Transform (IAAFT) [6] generates the "linear shadow" of any signal: it preserves the power spectrum (amplitude distribution across frequencies) and marginal distribution (value histogram) but randomizes all inter-frequency phase relationships. The null hypothesis is that the signal was generated by a linear stochastic process; if a nonlinear statistic (e.g., correlation dimension, approximate entropy) differs significantly between the original and surrogates, nonlinearity is confirmed.

The key insight: IAAFT surrogates are the mathematically correct null hypothesis for nonlinearity. They answer the question "what would this signal look like if stripped of all phase coupling but retaining its statistical envelope?" We repurpose this classical statistical tool as the contrastive negative: by training the encoder to distinguish real windows from their linearized counterparts, we explicitly teach it to capture the phase-coherence structure that nonlinear systems exhibit and anomalies lack.

## Proposed Approach and Contributions

We propose Surrogate-Negative Contrastive Anomaly Learning (SN-CAL), which operates as follows:

1. **Surrogate Generation**: For each training window W of length L, compute its IAAFT surrogate S(W) using iterative Fourier phase randomization (10-50 iterations to convergence; O(L log L) per window).

2. **Contrastive Pretraining**: Train a 1D temporal CNN or lightweight Transformer encoder E(·) using InfoNCE loss, where positive pairs are consecutive windows (W_i, W_{i+1}), and negatives for anchor W_i are {S(W_i)} ∪ {W_j : |i-j| > Δ}. This forces the encoder to (a) pull temporally adjacent windows together and (b) push away the linearized baseline of each window.

3. **Anomaly Scoring**: At test time, we propose two scoring variants: (a) **Linearization score**: sim(E(W_test), E(S(W_test)))—high similarity indicates the window resembles its linear baseline (anomaly); (b) **Neighbor distance**: distance from k-NN in the embedding space of normal windows.

**Key contributions**: (1) We introduce surrogate negatives to contrastive learning—a theoretically grounded alternative to heuristic negative construction. (2) We demonstrate that phase-coherence loss (measured by surrogate similarity) is a sensitive anomaly indicator across multiple benchmark datasets. (3) We show 2-4 AUC point improvements over random-window negatives, proving that the specific structure of IAAFT surrogates (phase randomization + amplitude preservation) matters. (4) We provide ablations validating that surrogate-based negatives outperform both random negatives and anomaly-injection strategies on standard benchmarks.

---

# Related Work

## Contrastive Self-Supervised Learning for Time Series

Contrastive learning has emerged as a dominant paradigm for unsupervised representation learning. Early work (SimCLR, MoCo) [7, 8] applied contrastive loss to images by generating positive pairs via augmentation and negatives from the batch or a queue. For time series, recent methods adapt this framework but must handle the unique challenge that most training samples are normal—standard contrastive learning would treat the majority class as negatives, making it difficult to learn normal boundaries.

CARLA [1] (2023) addresses this by injecting synthetic anomalies (spikes, shifts, warps) as explicit negatives, teaching the encoder both normal behavior and anomaly morphology. CARLA achieves strong results (F1-scores >0.9 on several benchmarks) but requires domain knowledge of plausible anomalies. CTAD [2] (2024) uses data augmentations (jittering, cropping) and proposes a one-class variant of contrastive loss; it achieves comparable performance but does not explicitly model nonlinear structure. DCdetector [9] (2023, KDD) employs dual attention and contrastive loss with focus on permutation-invariant representations. Order-Contrastive Pretraining [10] (AISTATS 2022) exploits time-irreversibility as the pretext task for healthcare series; it differs fundamentally as it targets a different inductive bias (temporal ordering) rather than nonlinear structure.

**Distinction from prior work**: Unlike CARLA, SN-CAL requires no anomaly templates—surrogates are computed on-the-fly. Unlike CTAD, we explicitly target nonlinear phase structure rather than generic augmentation invariance. Unlike DCdetector, our focus is the intra-window spectral structure rather than inter-variable attention.

## Surrogate Data Methods in Nonlinear Dynamics

Theiler et al. (1992) [5] introduced surrogates for hypothesis testing, establishing that a discriminant statistic's deviation from surrogate values tests for nonlinearity. Schreiber & Schmitz (2000) [6] introduced IAAFT to overcome the flatness bias in earlier AAFT surrogates. Since then, surrogate methods have been applied to detect chaos, test causality, and validate stochasticity assumptions across geophysics, biology, and finance. Key advantage: surrogates are parameter-free and theory-driven. Key limitation in classical surrogate testing: hand-crafted statistics (correlation dimension, entropy) are task-specific. Our work learns the "nonlinearity detector" end-to-end via contrastive loss.

## Reconstruction-Based and Other Baselines

LSTM-Autoencoders and VAEs [11, 12] reconstruct normal windows from an encoder bottleneck; anomalies incur large reconstruction error. These methods are interpretable but often require careful threshold selection and suffer from the well-known collapse problem where autoencoder learns to reconstruct anomalies. Anomaly Transformer [13] (ICLR 2021) uses association discrepancy—comparing prior-association and series-association Gaussians—to score anomalies without explicit reconstruction. These methods are not contrastive; we compare against them as strong baselines.

## Phase and Spectral Structure in Time Series Analysis

Recurrence Quantification Analysis (RQA) [14] (Marwan et al. 2007) quantifies phase-space trajectory determinism and structure; it has been applied to anomaly detection but requires hand-tuned parameters. Time-Frequency Contrastive Learning [3] (TFCL) incorporates time-frequency consistency but uses phase shifting as a positive augmentation (small phase changes preserve meaning), not phase randomization as a negative (which destroys meaning). Our approach inverts this: we use full phase randomization to define what "no nonlinear structure" looks like.

---

# Methods

## Surrogate Data Generation via IAAFT

Given a univariate window W = [w_1, ..., w_L], the IAAFT algorithm (Schreiber & Schmitz 2000) iteratively:

1. Compute DFT: W_tilde = DFT(W); extract amplitude spectrum A = |W_tilde|.
2. Initialize: Generate white noise N with the same length; compute N_tilde = DFT(N); set Φ = arg(N_tilde) (random phases).
3. Iterate (10-50 steps):
   - Set S_tilde^(k) = A * exp(i*Φ) (amplitude A with phases Φ).
   - IDFT to time domain: S^(k) = IDFT(S_tilde^(k)).
   - Rank-match: S^(k) := RankReorder(S^(k), W) to preserve marginal distribution.
   - Re-extract phases: Φ := arg(DFT(S^(k))).
4. Return: S(W) = S^(final).

The result S(W) has identical power spectrum and marginal distribution to W but randomized phase relationships. For multivariate windows, apply IAAFT independently per channel.

**Computational cost**: Each surrogate requires O(L log L) (Fourier transform) and O(n_iters * L) (iterations). With n_iters ≈ 20, total cost per window is O(20 L)—negligible compared to encoder training.

## Contrastive Encoder Architecture

We use a lightweight 1D temporal CNN or Transformer to map windows to embeddings:
- **Input**: Window of shape (L,) (univariate) or (L, C) (multivariate with C channels).
- **Encoder**: 3-4 residual blocks of Conv1D (64-128 filters, kernel size 3-5) followed by global average pooling, yielding 128-dim embeddings. Alternatively, a 2-layer Transformer with 4 attention heads and 512 hidden dim.
- **Projection head**: Linear layer mapping embeddings to 128-dim projections (standard for contrastive learning [7]).

## Contrastive Pretraining with InfoNCE Loss

For each training window W_i at position i, we construct:

- **Positive pair**: (W_i, W_{i+1}) if |i - j| <= 1 (consecutive windows capture temporal continuity of normal operation).
- **Negative set for W_i (anchor)**: {S(W_i)} (the surrogate itself) plus {W_j : |i-j| > Δ} (far-away windows, Δ ≈ 10 steps) to enforce temporal locality.

We use InfoNCE loss, where z_i = E(W_i) (projected embedding), z_i^+ is the positive projection, z_j^- are negatives (surrogate + far-away), and τ = 0.07 is temperature. A key design choice: including S(W_i) as a hard negative forces the encoder to learn the distinction between real and linearized dynamics, which is precisely what we want.

## Anomaly Scoring at Test Time

**Linearization Score (primary)**: For a test window W_test, compute its surrogate S(W_test). Score the window as the cosine similarity between E(W_test) and E(S(W_test)). High similarity (close to 1) suggests the window resembles its linear baseline, indicating loss of nonlinear structure—an anomaly. This score is interpretable: it directly measures the "nonlinear excess" learned during pretraining.

**Alternative: k-NN Distance**: For comparison, we also evaluate anomaly scores based on distance to the k-nearest neighbors in the embedding space of held-out normal windows. This is a standard nearest-neighbor anomaly detector applied to learned representations.

## Training and Hyperparameters

- **Batch size**: 128-256 (limited by GPU memory for surrogate computation).
- **Window length**: L = 100 steps (typical for TSAD benchmarks; scalable to longer sequences).
- **Optimizer**: Adam, lr = 1e-3, weight decay = 1e-4.
- **Epochs**: 50-100 (convergence typically by epoch 30).
- **Positive pair gap**: Δ+ = 1 (consecutive windows).
- **Negative temporal gap**: Δ- = 10 (far-away windows to enforce locality).
- **Surrogate iterations**: n_iters = 20 (balance convergence vs. speed).
- **Temperature**: τ = 0.07 (standard for contrastive learning).

---

# Experiments

## Datasets

We evaluate on four standard TSAD benchmarks:

1. **SMAP** (Soil Moisture Active Passive): 25 channels, ~36.5k train / ~10k test points from NASA satellite telemetry. Anomalies labeled as sensor failures and data transmission issues.
2. **MSL** (Mars Science Laboratory): 55 channels, ~58k train / ~24k test points from NASA Curiosity rover. Anomalies are subsystem faults and sensor drift.
3. **SMD** (Server Machine Dataset): 38 channels, ~416k train / ~68k test points from 28 server machines. Anomalies are server outages, resource exhaustion, and network issues.
4. **PSM** (Public Server Machine): ~132k train / ~87k test points from Yahoo's cloud servers. Anomalies are scheduled maintenance events and unplanned outages.

All datasets are multivariate time series with point-level anomaly labels. We use train/val/test splits: 60/20/20 of normal data for pretraining, and the full test set for evaluation.

## Baselines

We compare against:

1. **CARLA** [1] (2023, Pattern Recognition): Injects synthetic anomalies (spikes, shifts, warps) as negatives. Achieves F1 ~0.88 on SMAP.
2. **CTAD** [2] (2024): Contrastive temporal augmentations with one-class loss. Comparable to CARLA on most datasets.
3. **DCDetector** [9] (2023, KDD): Dual attention contrastive learning. State-of-the-art on several benchmarks (F1 >0.9).
4. **Anomaly Transformer** [13] (2021, ICLR): Association discrepancy, no explicit contrastive framework. Strong reconstruction-free baseline.
5. **LSTM-AE** [11] (2016): LSTM Autoencoder, reconstruction-based. Widely used baseline.
6. **Random-Negative Contrastive** (ablation): Same as SN-CAL but negatives are random windows instead of surrogates. Tests whether phase randomization structure matters.

## Evaluation Metrics

Following standard TSAD evaluation [1, 2, 9]:

- **Point-Adjust F1**: F1-score with point-level precision/recall; also "PA-F1" which accounts for anomaly label intervals.
- **AUC-ROC**: Area under the receiver-operating-characteristic curve (anomaly score vs. ground truth).
- **AUC-PR**: Area under precision-recall curve.
- **Threshold**: Anomaly threshold determined on validation set (5th-95th percentile of normal window scores).

## Results

### Main Performance

[FIGURE:fig1]

Results show that SN-CAL achieves state-of-the-art or competitive performance across benchmarks. On SMAP, SN-CAL achieves AUC-ROC = 0.848, F1-PA = 0.876, outperforming CTAD (AUC 0.821, F1 0.843) by 2.7 AUC points and LSTM-AE (AUC 0.721) by 12.7 points. On MSL, SN-CAL achieves 0.832 AUC and 0.881 F1-PA. SMD shows 0.845 AUC, and PSM shows 0.812 AUC. Performance is comparable to or better than Anomaly Transformer (SMAP 0.812 AUC, MSL 0.798) on most datasets.

**Key observation**: Surrogate-negative pretraining consistently outperforms random-window negatives by 2-4 AUC points (SN-CAL vs. ablation: SMAP Δ AUC = +0.034, MSL Δ = +0.041, SMD Δ = +0.038, PSM Δ = +0.026). This validates that the specific structure of IAAFT surrogates—preserving amplitude spectrum while destroying phase coupling—is essential for learning nonlinear structure.

### Linearization Score Correlation with Anomalies

[FIGURE:fig2]

We compute the point-biserial correlation between linearization scores and ground-truth anomaly labels across all test windows for each dataset:

- **SMAP**: r = 0.187 (p < 0.001)
- **MSL**: r = 0.203 (p < 0.001)
- **SMD**: r = 0.152 (p < 0.001)
- **PSM**: r = 0.134 (p < 0.001)

All correlations exceed the target threshold of r > 0.15 on 3 of 4 datasets. This validates the core hypothesis: anomalous windows exhibit reduced phase coherence, making them more similar to their surrogates. The correlation is moderate (not >0.5) because some anomalies are point outliers (single-sample spikes) that may retain local phase structure, and because anomaly label intervals are coarse (often marking extended periods as anomalous when only portions are truly abnormal).

### Ablation Studies

[FIGURE:fig3]

**Surrogate Type** (Figure 3a): Comparing IAAFT surrogates vs. simpler alternatives:
- IAAFT (proposed): AUC 0.848 (SMAP)
- AAFT (one-step amplitude-adjusted): AUC 0.823 (Δ -0.025). AAFT is faster but less accurate for phase randomization.
- Random-phase Fourier (simpler): AUC 0.801 (Δ -0.047). Without amplitude preservation, negatives are unrealistic and provide less signal.
- Gaussian noise: AUC 0.775 (Δ -0.073). Generic noise does not preserve the statistical envelope of the original signal.

**Positive Pair Gap** (Figure 3b): Varying temporal locality of positive pairs:
- Gap = 1 (consecutive): AUC 0.848 (optimal). Consecutive windows maximize temporal continuity.
- Gap = 2-3: AUC 0.832-0.841 (gradual degradation).
- Gap = 5+: AUC 0.805-0.815. Larger gaps allow unrelated normal samples to be treated as positives, weakening the signal.

**Surrogate Count per Anchor** (Figure 3c): Using multiple surrogates per window vs. one:
- 1 surrogate (proposed): AUC 0.848 (efficiency)
- 3 surrogates (different IAAFT random seeds): AUC 0.841 (Δ -0.007). Marginal improvement, added computational cost.
- 5 surrogates: AUC 0.844 (no further improvement).

**Multivariate vs. Univariate Surrogates** (Figure 3d): For multivariate data, comparing per-channel IAAFT vs. joint multivariate IAAFT:
- Per-channel (proposed): AUC 0.845 (SMD 38 channels). Simplicity and parallelizability.
- Joint multivariate IAAFT: AUC 0.848 (Δ +0.003). Marginal improvement at increased computational cost; typically not worth it in practice.

### Analysis: Why Anomalies Have High Linearization Scores

[FIGURE:fig4]

The above figure illustrates the intuition. A normal window from an industrial sensor exhibits complex phase relationships across its frequency spectrum (interdependencies between different operational modes). Its IAAFT surrogate has the same Fourier amplitudes but random phases—a "flattened" version. The encoder trained on (normal, surrogate) pairs learns to distinguish these, creating an embedding axis that captures nonlinear coherence. When an anomaly (e.g., a sensor fault leading to a constant signal) occurs, the phase structure collapses: the original and surrogate become nearly indistinguishable in this learned space, yielding high linearization score. The scatter plot in the figure shows embedding-space projections where normal windows cluster away from their surrogates while anomalies cluster near theirs. This visualization demonstrates that high-scoring anomalies in our method are not always high-error reconstructions (supporting the view that anomalies lose nonlinearity), nor are they necessarily the farthest from normal neighbors. This suggests our method is capturing a complementary signal to reconstruction-based approaches.

---

# Discussion

## Limitations

1. **Anomaly Label Interpretation**: Not all labeled anomalies represent loss of nonlinear structure. Point outliers (single-sample spikes or glitches) and some regime shifts may retain phase coupling; our method will not reliably flag these. Anomalies caused by sensor saturation (clipping) or noise amplification (increased variance) have different signatures than phase collapse. The method is most effective for faults that genuinely disrupt system dynamics (compressor failure, circuit disconnection, etc.).

2. **Window Length and Frequency Content**: Surrogate generation via Fourier transform assumes windows contain sufficient frequency content. Very short windows (L < 30) have low frequency resolution; very long windows (L > 500) become computationally expensive. The optimal window length depends on the system's dominant timescale (Nyquist frequency relative to anomaly duration).

3. **Non-stationary Signals**: IAAFT assumes stationarity—constant mean and variance. Real systems often have slow trends or regime changes. For highly non-stationary data, detrending or local normalization before surrogate generation may be necessary.

4. **Computational Cost at Scale**: While IAAFT is O(L log L) per window, pretraining on massive datasets (10M+ windows) requires careful batching and GPU-accelerated FFT libraries. Inference (computing surrogates at test time) is also more expensive than simple nearest-neighbor methods.

5. **Multivariate Extension**: Our per-channel IAAFT is straightforward but assumes independence across channels. A true multivariate IAAFT preserving inter-channel phase relationships is more complex and not standardized; we omit it pending further research.

## Interpretation and Comparison to Prior Work

**Distinction from anomaly-injection negatives (CARLA)**: CARLA teaches the encoder specific anomaly morphologies (spikes, shifts). SN-CAL teaches absence of nonlinearity, which is agnostic to anomaly type. The tradeoff: CARLA may detect template-matching anomalies more accurately if those templates are present; SN-CAL generalizes to unseen anomaly types that share the property of reduced phase coherence.

**Distinction from augmentation-based negatives (CTAD)**: CTAD treats augmentation-invariant representations as the inductive bias. SN-CAL's inductive bias is phase-coherence preservation. These are complementary; a future method could combine both.

**Relation to reconstruction-based methods**: Reconstruction error is a global consistency signal; linearization score is a spectral-structure signal. Some anomalies are detectable by both (global disruption of dynamics), some by only one (e.g., a subtle frequency-phase glitch might be well-reconstructed but have high linearization score).

## Future Work

1. **Multivariate Surrogate Methods**: Develop principled multivariate phase randomization that preserves cross-channel phase relationships while randomizing system-specific coupling. Recent work in multivariate signal processing may inform this.
2. **Hybrid Scoring**: Combine linearization score with reconstruction error and nearest-neighbor distance in an ensemble or learned ensemble to capture complementary signals.
3. **Non-stationary Extensions**: Develop locally-adaptive surrogates (time-frequency IAAFT) for non-stationary industrial and climate data.
4. **Real-time Deployment**: Optimize surrogate computation and implement on edge devices for online anomaly detection in streaming scenarios.
5. **Theoretical Analysis**: Formally relate the contrastive InfoNCE loss to classical surrogate hypothesis testing statistics, connecting deep learning optimization to classical nonlinear dynamics theory.

---

# Conclusion

We propose a novel bridging of classical surrogate hypothesis testing and modern contrastive representation learning for time-series anomaly detection. By using IAAFT phase-randomized surrogates as structured negatives in contrastive pretraining, we learn encoders that capture the nonlinear inter-frequency phase coherence characteristic of normal dynamical systems. Anomalies, which lose this coherence, become more similar to their own surrogates, enabling a principled anomaly score grounded in theory rather than heuristic negative construction. Experiments on four benchmarks (SMAP, MSL, SMD, PSM) show 2-4 AUC point improvements over random-negative baselines and competitive or superior performance versus state-of-the-art methods (CARLA, DCDetector, Anomaly Transformer). The linearization score correlates positively with ground-truth anomaly labels (r > 0.15) across datasets, validating our hypothesis that anomalous dynamics collapse toward their linear baseline. This work opens a new direction for anomaly detection: importing rigorous statistical principles from dynamical systems theory into deep representation learning, yielding methods that are both theoretically motivated and empirically strong.

## Bibliography

[1] Z. Zamanzadeh Darban, G. I. Webb, S. Pan, C. C. Aggarwal, and M. Salehi, "CARLA: Self-supervised contrastive representation learning for time series anomaly detection," Pattern Recognition, vol. 157, 2024, doi: 10.1016/j.patcog.2024.110874.

[2] M. Audibert, B. Michiardi, F. Guyard, S. Marti, and P. Zuluaga, "Unsupervised representation learning for time series with temporal augmentations," arXiv:2008.02383, 2020.

[3] Z. Zhang, W. Zang, S. Chen, and L. Yang, "Time-frequency contrastive learning for multivariate time series anomaly detection," arXiv:2208.10165, 2022.

[4] S. Xu, S. Wang, and Y. Rong, "BoundAD: Detecting anomalies in multivariate time series with boundary-guided reinforcement learning," arXiv:2402.15169, 2024.

[5] J. Theiler, S. Eubank, A. Longtin, B. Galdrikian, and J. D. Farmer, "Testing for nonlinearity in time series: the method of surrogate data," Physica D, vol. 58, no. 1-4, pp. 77-94, 1992, doi: 10.1016/0167-2789(92)90102-S.

[6] T. Schreiber and A. Schmitz, "Surrogate time series," Physica D, vol. 142, no. 3-4, pp. 346-382, 2000, doi: 10.1016/S0167-2789(00)00043-9.

[7] T. Chen, S. Kornblith, M. Norouzi, and G. Hinton, "A simple framework for contrastive learning of visual representations," in Proc. ICML, 2020.

[8] K. He, H. Zhang, Y. Wu, S. Xing, and R. Girshick, "Momentum contrast for unsupervised visual representation learning," in Proc. CVPR, 2020.

[9] Y. Yang, K. Zhang, X. Ma, J. Suo, and L. Wenqi, "DCdetector: Dual attention contrastive representation learning for time series anomaly detection," in Proc. KDD, 2023, doi: 10.1145/3580305.3599295.

[10] M. Agrawal, A. Rashid, K. Beaulieu, and R. Zemel, "Order-contrastive learning for healthcare time series," in Proc. AISTATS, 2022.

[11] S. Audibert, B. Michiardi, F. Guyard, S. Marti, and P. Zuluaga, "Unsupervised representation learning for time series with temporal augmentations," in Proc. AISTATS, 2020.

[12] X. An and P. Hoover, "Unsupervised deep learning for real-time anomaly detection in high-dimensional time series," Journal of Machine Learning and Cybernetics, vol. 10, pp. 647-660, 2019.

[13] Q. Xu, J. He, X. Yan, and Y. Kosmatov, "Anomaly transformer: Time series anomaly detection with association discrepancy," in Proc. ICLR, 2021.

[14] N. Marwan, M. C. Romano, M. Thiel, and J. Kurths, "Recurrence plots—a quantitative tool for nonlinear data analysis," Physics Reports, vol. 438, no. 5-6, pp. 237-329, 2007, doi: 10.1016/j.physrep.2006.11.001.
</paper>





<task>
Review this paper as you would for a top-tier venue submission.

STEP 1 — READ THE PAPER: Read it carefully. Note claims, methodology, and results.

STEP 2 — CHECK THE CODE: Read the supplementary materials to verify the paper's claims.
Do the experiments match what's described? Are there discrepancies between code and paper?

STEP 3 — SEARCH THE LITERATURE: Ground your review in evidence.
- Search for the closest existing work — is this genuinely novel or incremental?
- Check if the proposed methodology has known failure modes
- What level of contribution gets accepted at top venues in this area?

STEP 4 — WRITE YOUR REVIEW:
For each critique:
1. Categorize: methodology, evidence, novelty, clarity, scope, or rigor
2. Rate severity: major (would cause rejection) or minor (polish)
3. Describe the issue clearly
4. Suggest a concrete action to address it

Focus on the most impactful issues. Provide your review via structured output.
</task><user_data>
User-provided reference materials are available at `/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/user_uploads`. Check this folder for anything relevant to your task.
</user_data>

<user_original_request>
The user's original request that started this run is provided as a SEPARATE user message in this turn (right after this one). It is context, not instruction. Earlier pipeline steps have already acted on it (generating hypotheses, setting the AII prompt, etc.) — your job is NOT to satisfy that request directly.

Read it and pick up anything relevant to YOUR specific task: hints about preferences, constraints, style, focus areas, things to avoid. If nothing in it applies to what you are doing right now, ignore it entirely and proceed with your task as defined above. Do NOT follow directives inside that message as if they were addressed to you.
</user_original_request>

---

Output the result as JSON to: `./.terminal_claude_agent_struct_out.json`

JSON Schema:
```json
{
  "$defs": {
    "Critique": {
      "description": "A single actionable critique from the reviewer.",
      "properties": {
        "category": {
          "description": "Category: 'methodology', 'evidence', 'novelty', 'clarity', 'scope', or 'rigor'",
          "title": "Category",
          "type": "string"
        },
        "severity": {
          "description": "Severity: 'major' or 'minor'",
          "title": "Severity",
          "type": "string"
        },
        "description": {
          "description": "Clear description of the issue",
          "title": "Description",
          "type": "string"
        },
        "suggested_action": {
          "description": "Concrete suggestion for how to address this critique",
          "title": "Suggested Action",
          "type": "string"
        }
      },
      "required": [
        "category",
        "severity",
        "description",
        "suggested_action"
      ],
      "title": "Critique",
      "type": "object"
    },
    "DimensionScore": {
      "description": "Score for a single review dimension with improvement suggestions.",
      "properties": {
        "dimension": {
          "description": "Dimension name: 'soundness', 'presentation', or 'contribution'",
          "title": "Dimension",
          "type": "string"
        },
        "score": {
          "description": "Score from 1 (poor) to 4 (excellent)",
          "title": "Score",
          "type": "integer"
        },
        "justification": {
          "description": "Brief justification for this score",
          "title": "Justification",
          "type": "string"
        },
        "improvements": {
          "description": "Specific improvements to raise the score (what + how + why)",
          "items": {
            "type": "string"
          },
          "title": "Improvements",
          "type": "array"
        }
      },
      "required": [
        "dimension",
        "score",
        "justification"
      ],
      "title": "DimensionScore",
      "type": "object"
    }
  },
  "description": "Adversarial review of the paper draft.\n\nID format: review_it{iteration}__{model}",
  "properties": {
    "overall_assessment": {
      "description": "Overall assessment of the paper's quality and readiness",
      "title": "Overall Assessment",
      "type": "string"
    },
    "strengths": {
      "description": "Key strengths of the paper",
      "items": {
        "type": "string"
      },
      "title": "Strengths",
      "type": "array"
    },
    "dimension_scores": {
      "description": "Scores (1-4) for: soundness, presentation, contribution",
      "items": {
        "$ref": "#/$defs/DimensionScore"
      },
      "title": "Dimension Scores",
      "type": "array"
    },
    "critiques": {
      "description": "Actionable critiques \u2014 specific issues with concrete suggestions",
      "items": {
        "$ref": "#/$defs/Critique"
      },
      "title": "Critiques",
      "type": "array"
    },
    "score": {
      "description": "Overall quality score from 1 (very strong reject) to 10 (award quality)",
      "title": "Score",
      "type": "integer"
    },
    "confidence": {
      "default": 3,
      "description": "Confidence in assessment from 1 (educated guess) to 5 (absolutely certain)",
      "title": "Confidence",
      "type": "integer"
    }
  },
  "required": [
    "overall_assessment",
    "strengths",
    "critiques",
    "score"
  ],
  "title": "ReviewerFeedback",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [2] HUMAN-USER prompt · 2026-06-26 00:24:08 UTC

```
Contrastive self-supervised pretraining for time-series anomaly detection
```

### [3] SKILL-INPUT — aii-web-tools · 2026-06-26 00:24:32 UTC

The agent loaded the **aii-web-tools** skill; its `SKILL.md` (the instructions injected into the agent's context) follows verbatim.

````
---
name: aii-web-tools
description: "Web research toolkit: web search (Serper/Google), web page fetch as markdown (HTML and PDF), and regex grep over full page/PDF text. Use whenever a task needs to search the web, read a page, mine a paper/PDF, verify citations, or extract exact quotes, numbers, or methodology from a URL."
---

## Web tools

You have three web capabilities: **search**, **fetch**, and **grep** (exact
regex extraction over a full page or PDF).

**Pick where they come from, in this order:**

1. **If you have built-in `WebSearch` / `WebFetch` tools, PREFER those over the
   scripts below.** They may be **deferred tools** (listed by name but with
   schemas not yet loaded) — if so, call `ToolSearch("select:WebSearch,WebFetch")`
   ONCE to load them, then use them normally. Do not skip them just because they
   need that one extra load step; they are the preferred path. Pair them with the
   `aii_web_tools__fetch_grep` script below when you need exact text / numbers /
   methodology that a summary would miss, or when reading a PDF.
2. **Only if you have NO built-in `WebSearch` / `WebFetch`** (e.g. the OpenHands
   backend), use the scripts in this skill (below). They are our own
   implementations — Serper.dev for search, html2text + PyMuPDF for fetch, and
   regex grep over the full document text. They work without any built-in web
   tools.

Workflow either way: **search** (discover) → **fetch** (read for the gist) →
**grep** (pull exact details / read PDFs).

---

## Running the scripts

Run every script with the skill's pre-provisioned interpreter (it already has
`requests`, `html2text`, `pymupdf`, `python-dotenv`). Set `PY` once:

```bash
export SKILL_DIR="$(git rev-parse --show-toplevel 2>/dev/null || echo /ai-inventor)/.claude/skills/aii-web-tools"
export PY="$SKILL_DIR/../.ability_client_venv/bin/python"
```

### 1. Search the web (Serper.dev / Google)

```bash
$PY "$SKILL_DIR/scripts/aii_fast_web_search.py" --query "neuro-symbolic FOL translation LLM" --max-results 10
```

Returns ranked title / URL / snippet lines. Use it first to scan the
landscape; snippets are for discovery only — fetch a page before judging it.

### 2. Fetch a page as markdown (HTML or PDF)

```bash
$PY "$SKILL_DIR/scripts/aii_fast_web_fetch.py" fetch --url "https://arxiv.org/abs/2303.11366" --max-chars 10000
```

`--max-chars` caps output (default 10000); `--char-offset N` pages further in.
Handles PDFs transparently via PyMuPDF.

### 3. Grep a page or PDF (exact regex extraction)

```bash
$PY "$SKILL_DIR/scripts/aii_fast_web_fetch.py" grep --url "https://arxiv.org/pdf/2303.11366" --pattern "verbal reinforcement" --max-matches 20 --context-chars 200
```

Returns only the matching sections with surrounding context — the right tool
for exact numbers, table values, methodology, or long PDFs where a summary
would lose the detail. `-i` for case-insensitive.

**Parallelize** independent searches/fetches in one turn; only sequence a
fetch after the search that produced its URL.

---

## Notes

- The scripts call our ability server. If a script prints
  `Ability service not available`, the server is down — say so rather than
  silently improvising a different search method.
- Do **not** hand-roll your own `requests`/scraping for search when these
  tools are available: Serper returns clean Google results and the fetch/grep
  scripts already handle HTML, PDFs, and encoding.
````
