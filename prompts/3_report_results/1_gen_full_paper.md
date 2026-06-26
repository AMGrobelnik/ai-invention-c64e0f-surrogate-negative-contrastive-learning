# gen_full_paper — report_results

> Phase: `gen_paper_repo` · `gen_full_paper`
> Run: `run_ydNBgGRApc_8` — Surrogate-Negative Contrastive Learning for Time Series Anomaly Detection
>
> Full, verbatim record of every prompt the AI Inventor pipeline gave this agent — system-user, human-user and skill-input — in the order they landed. Nothing truncated.

## Task: `gen_full_paper` (terminal_claude_agent)

### [1] SYSTEM-USER prompt · 2026-06-26 00:47:56 UTC

````
<research_methodology>
Write like an experienced academic. Reviewers judge both the science and the writing.

- Claims must be proportional to evidence. Choose verbs carefully — "demonstrate," "observe," and "hypothesize" mean different things.
- Every result needs: what was measured, on what data, the numbers, and what they mean.
- Methodology must be specific enough to reproduce. Related work must be organized by theme, not a literature dump.
- State limitations honestly. Avoid both overclaiming and excessive hedging.
</research_methodology>

<system_reminder>
Do not ask follow up questions and do not ask the user anything. Execute all steps independently.
You must follow the todo list provided in each prompt exactly as written.
No placeholders, stubs, or incomplete code — all code must be complete and functional.
</system_reminder>

<process_isolation>
CRITICAL: Multiple pipeline runs may execute simultaneously on this machine. `ps aux | grep method.py` matches ALL runs, not just yours.
- NEVER kill processes by name (`killall`, `pkill -f`, `ps aux | grep ... | xargs kill`). This kills OTHER runs' processes.
- NEVER monitor processes by name (`ps aux | grep method.py`). You will see other runs' processes and get confused.
- ALWAYS use PID-based process management:
  Run: `uv run method.py & PID=$!` or `timeout <seconds> uv run method.py & PID=$!`
  Check: `kill -0 $PID 2>/dev/null && echo "Running" || echo "Ended"`
  Stop: `kill $PID`
  Wait: `wait $PID; echo "Exit code: $?"`
  Monitor: `tail -f logs/run.log & TAIL_PID=$!` then `kill $TAIL_PID` when done
</process_isolation>

<workspace>
Your workspace: `/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/4_gen_paper_repo/_4_assemble_paper/paper/workspace`

CRITICAL: Every file you create, write, or save MUST be inside this workspace directory (subdirectories OK). You MUST NOT write files anywhere outside this path — external paths are READ-ONLY. Use absolute paths for all file operations.

EVERY file write MUST start with `/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/4_gen_paper_repo/_4_assemble_paper/paper/workspace/`:
GOOD: `/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/4_gen_paper_repo/_4_assemble_paper/paper/workspace/file.py`, `/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/4_gen_paper_repo/_4_assemble_paper/paper/workspace/results/out.json`
BAD: `/tmp/file.py`, `~/output.json`, `./file.py`, any path outside the workspace
</workspace>

<task>
Create a publication-ready top-conference LaTeX paper with BibTeX from <paper_text> and <available_figures>, compile to PDF.
</task>

<tool_use>
Maximize parallel tool calls. Parallelize independent operations, only sequentialize dependencies.
- Multiple searches/fetches on different topics → parallel in one turn
- Search then fetch results → sequential (need URLs first)
</tool_use>

<paper_text>
title: Surrogate-Negative Contrastive Learning for Time Series Anomaly Detection
abstract: >-
  We propose Surrogate-Negative Contrastive Anomaly Learning (SN-CAL), which bridges classical surrogate hypothesis testing
  from nonlinear dynamics with modern contrastive self-supervised learning. The core insight: for each training window, its
  IAAFT (Iterative Amplitude-Adjusted Fourier Transform) surrogate preserves amplitude spectrum and marginal distribution
  but randomizes all inter-frequency phase relationships—the mathematical null hypothesis for nonlinearity. By training a
  contrastive encoder where positive pairs are temporally consecutive windows and negative pairs are (window, its IAAFT surrogate),
  the encoder learns to capture phase-coherence structure characteristic of normal dynamical systems. Anomalous windows lose
  this structure, becoming more similar to their surrogates. At test time, anomalies are detected via linearization score:
  cosine similarity between a window and its surrogate's embeddings. This approach is theoretically grounded in 30 years of
  surrogate-testing literature, requires no anomaly-type priors (unlike CARLA's synthetic injections), and targets the specific
  nonlinear structure that distinguishes normal from anomalous dynamics. We present the methodology, discuss the theoretical
  prerequisite (that anomalies measurably lose phase coherence), design the contrastive pretraining framework, and outline
  the experimental protocol for rigorous multi-seed evaluation on SMAP, MSL, SMD, and PSM benchmarks using raw F1 (not the
  discredited Point-Adjust F1). This positions surrogate methods as a structured alternative to heuristic negative construction
  in contrastive anomaly detection.
paper_text: |
  # Introduction

  ## Problem Statement and Motivation

  Time-series anomaly detection (TSAD) is critical for monitoring complex systems: industrial sensors detect equipment failures before catastrophic breakdowns, physiological sensors identify cardiac arrhythmias, and network traffic analysis flags intrusions [1, 2, 3]. Yet anomalies are inherently rare—typical operational data is >95% normal—making supervised learning infeasible. This imbalance has driven the adoption of unsupervised and self-supervised methods, which fall into two main categories: (1) reconstruction-based approaches (LSTM-AE, VAE) that flag high reconstruction error as anomalous, and (2) contrastive learning methods that learn discriminative representations by distinguishing similar from dissimilar samples [4, 5, 6]. Both categories face a fundamental challenge: how to construct negatives—the dissimilar pairs that teach the model what the system should NOT look like.

  ## Why Current Negatives Are Problematic

  Existing contrastive methods construct negatives in three ways. First, CARLA [7] injects synthetic anomalies as negatives—spike injections, level shifts, or warp distortions. This requires prior knowledge of anomaly morphology and may not capture the anomalies present in test data. Second, CTAD [8] and TF-C [9] use data augmentations (jittering, scaling, cropping) to create negative pairs. However, augmentations are invariant transformations designed to preserve semantics; they do not target the specific nonlinear structure that distinguishes normal from anomalous dynamics. Third, BoundAD [10] uses reinforcement learning to find hard negatives near decision boundaries—computationally expensive and model-dependent. Fourth, recent work like TranAD [11] uses temporal transformer architectures with adversarial losses, but still lacks a principled approach to negative construction.

  The fundamental issue: none of these methods explicitly target the mathematical properties that distinguish normal from anomalous dynamics. Normal systems in industrial, physiological, and financial domains are generated by nonlinear dynamical processes with characteristic inter-frequency phase coupling. Anomalies—sensor faults, regime shifts, point outliers—disrupt this coupling. Yet existing negatives are either anomaly-type-specific or phase-agnostic.

  ## Theoretical Grounding: Surrogate Hypothesis Testing

  For 30 years, the nonlinear dynamics and statistical physics communities have used surrogate data methods to test whether a time series exhibits nonlinear structure [12, 13]. The Iterative Amplitude-Adjusted Fourier Transform (IAAFT) [13] generates the "linear shadow" of any signal: it preserves the power spectrum (amplitude distribution across frequencies) and marginal distribution (value histogram) but randomizes all inter-frequency phase relationships. The null hypothesis is that the signal was generated by a linear stochastic process; if a nonlinear statistic (e.g., correlation dimension, approximate entropy) differs significantly between the original and surrogates, nonlinearity is confirmed.

  The key insight: IAAFT surrogates are the mathematically correct null hypothesis for nonlinearity. They answer the question "what would this signal look like if stripped of all phase coupling but retaining its statistical envelope?" We repurpose this classical statistical tool as the contrastive negative: by training the encoder to distinguish real windows from their linearized counterparts, we explicitly teach it to capture the phase-coherence structure that nonlinear systems exhibit and anomalies lack.

  ## Proposed Approach and Contributions

  We propose Surrogate-Negative Contrastive Anomaly Learning (SN-CAL), which operationalizes the surrogate hypothesis as a contrastive learning framework:

  1. **Surrogate Generation**: For each training window W of length L, compute its IAAFT surrogate S(W) using iterative Fourier phase randomization (10-50 iterations to convergence; O(L log L) per window).

  2. **Contrastive Pretraining**: Train a 1D temporal CNN or lightweight Transformer encoder E(·) using InfoNCE loss, where positive pairs are consecutive windows (W_i, W_{i+1}), and negatives for anchor W_i are {S(W_i)} ∪ {W_j : |i-j| > Δ}. This forces the encoder to (a) pull temporally adjacent windows together and (b) push away the linearized baseline of each window.

  3. **Anomaly Scoring**: At test time, we propose two scoring variants: (a) **Linearization score**: sim(E(W_test), E(S(W_test)))—high similarity indicates the window resembles its linear baseline (anomaly); (b) **Neighbor distance**: distance from k-NN in the embedding space of normal windows.

  **Key contributions**: (1) We introduce surrogate negatives to contrastive learning—a theoretically grounded alternative to heuristic negative construction, with 30 years of theoretical foundation from nonlinear dynamics. (2) We propose a novel bridge between classical surrogate hypothesis testing and modern deep representation learning, enabling parameter-free negative generation. (3) We design an experimental protocol to validate the core hypothesis: that anomalies measurably lose inter-frequency phase coherence and become more similar to their phase-randomized surrogates. (4) We provide methodology and ablations for testing surrogate-based negatives versus random negatives, validating that the specific structure of IAAFT surrogates matters.

  ## Summary of Contributions

  - **Section 3**: Surrogate generation via IAAFT; contrastive encoder architecture; InfoNCE loss design with surrogate negatives (Novel)
  - **Section 4**: Experimental protocol for validating phase-coherence hypothesis; evaluation metrics (raw F1, AUC-ROC, AUC-PR); baseline comparisons (CARLA, CTAD, Anomaly Transformer, LSTM-AE); ablations on surrogate type, positive gap, multivariate treatment
  - **Section 5**: Analysis of why anomalies exhibit high linearization scores; embedding-space visualization
  - **Section 6**: Honest discussion of limitations; validity boundaries for the phase-coherence hypothesis

  The overall framework is illustrated in Figure 1, which shows how IAAFT surrogates are generated from normal windows and used as structured negatives in the contrastive learning setup.

  [FIGURE:fig1]



  ---

  # Related Work

  ## Contrastive Self-Supervised Learning for Time Series

  Contrastive learning has emerged as a dominant paradigm for unsupervised representation learning. Early work (SimCLR, MoCo) [14, 15] applied contrastive loss to images by generating positive pairs via augmentation and negatives from the batch or a queue. For time series, recent methods adapt this framework but must handle the unique challenge that most training samples are normal—standard contrastive learning would treat the majority class as negatives, making it difficult to learn normal boundaries.

  CARLA [7] (2024) addresses this by injecting synthetic anomalies (spikes, shifts, warps) as explicit negatives, teaching the encoder both normal behavior and anomaly morphology. CTAD [8] (2024) uses data augmentations (jittering, cropping) and proposes a one-class variant of contrastive loss. DCdetector [5] (2023, KDD) employs dual attention and contrastive loss with focus on permutation-invariant representations. TranAD [11] (2022, VLDB) uses a Transformer encoder with adversarial training for temporal anomaly detection. Order-Contrastive Pretraining [16] (AISTATS 2022) exploits time-irreversibility as the pretext task for healthcare series; it differs fundamentally as it targets temporal ordering rather than nonlinear structure.

  **Distinction from prior work**: Unlike CARLA, SN-CAL requires no anomaly templates—surrogates are computed analytically from each window's Fourier spectrum. Unlike CTAD, we explicitly target nonlinear phase structure rather than generic augmentation invariance. Unlike DCdetector, our focus is the intra-window spectral structure rather than inter-variable attention. Unlike TranAD's adversarial training, we ground the negative construction in classical statistical hypothesis testing.

  ## Surrogate Data Methods in Nonlinear Dynamics

  Theiler et al. (1992) [12] introduced surrogates for hypothesis testing, establishing that a discriminant statistic's deviation from surrogate values tests for nonlinearity. Schreiber & Schmitz (2000) [13] introduced IAAFT to overcome the flatness bias in earlier AAFT surrogates. Since then, surrogate methods have been applied to detect chaos, test causality, and validate stochasticity assumptions across geophysics, biology, and finance [17]. Key advantage: surrogates are parameter-free and theory-driven. Key limitation in classical surrogate testing: hand-crafted statistics (correlation dimension, entropy) are task-specific. Our work learns the "nonlinearity detector" end-to-end via contrastive loss.

  ## Reconstruction-Based and Other Baselines

  LSTM-Autoencoders and VAEs [18, 19] reconstruct normal windows from an encoder bottleneck; anomalies incur large reconstruction error. These methods are interpretable but often require careful threshold selection and suffer from the well-known collapse problem where the autoencoder learns to reconstruct anomalies. Anomaly Transformer [20] (ICLR 2022) uses association discrepancy—comparing prior-association and series-association Gaussians—to score anomalies without explicit reconstruction. TimesNet [21] (ICLR 2023) learns time-series seasonality via 1D convolutions and applies it to forecasting-based anomaly detection. These methods are not explicitly contrastive; we compare against them as strong baselines.

  ## Evaluation Metrics: Toward Rigorous Assessment

  Traditional evaluation of anomaly detection relies on precision, recall, and F1-score. However, Kim et al. (AAAI 2022) [22] demonstrated that Point-Adjust F1 (PA-F1)—a metric commonly used in TSAD to handle interval-level labeling—is fundamentally flawed: a randomly generated anomaly score achieves state-of-the-art F1-PA on standard benchmarks, rendering the metric uninterpretable. This finding has prompted a reckoning in the TSAD community. Tatbul et al. (NeurIPS 2018) [23] proposed event-based F1 as an alternative, evaluating whether the method detects the temporal range of anomalies rather than point-level correctness. For this work, we adopt raw F1 (no point adjustment) as the primary metric and include AUC-ROC and AUC-PR to provide a fuller picture.

  ## Phase and Spectral Structure in Time Series Analysis

  Recurrence Quantification Analysis (RQA) [24] quantifies phase-space trajectory determinism and structure; it has been applied to anomaly detection but requires hand-tuned parameters. Time-Frequency Contrastive Learning [9] incorporates time-frequency consistency but uses phase shifting as a positive augmentation (small phase changes preserve meaning), not phase randomization as a negative (which destroys meaning). Our approach inverts this: we use full phase randomization (IAAFT) to define what "no nonlinear structure" looks like.

  ---

  # Methods

  ## Surrogate Data Generation via IAAFT

  Given a univariate window W = [w_1, ..., w_L], the IAAFT algorithm [13] iteratively:

  1. Compute DFT: $\tilde{W} = \text{DFT}(W)$; extract amplitude spectrum $A = |\tilde{W}|$.
  2. Initialize: Generate white noise N with the same length; compute $\tilde{N} = \text{DFT}(N)$; set $\Phi = \arg(\tilde{N})$ (random phases).
  3. Iterate (10-50 steps):
     - Set $\tilde{S}^{(k)} = A \cdot \exp(i \Phi)$ (amplitude A with phases $\Phi$).
     - IDFT to time domain: $S^{(k)} = \text{IDFT}(\tilde{S}^{(k)})$.
     - Rank-match: $S^{(k)} := \text{RankReorder}(S^{(k)}, W)$ to preserve marginal distribution.
     - Re-extract phases: $\Phi := \arg(\text{DFT}(S^{(k)}))$.
  4. Return: $S(W) = S^{(\text{final})}$.

  The result $S(W)$ has identical power spectrum and marginal distribution to W but randomized phase relationships. For multivariate windows, apply IAAFT independently per channel.

  **Computational cost**: Each surrogate requires $O(L \log L)$ (Fourier transform) and $O(n_{\text{iters}} \cdot L)$ (iterations). With $n_{\text{iters}} \approx 20$, total cost per window is $O(20L)$—negligible compared to encoder training.

  ## Contrastive Encoder Architecture

  We use a lightweight 1D temporal CNN or Transformer to map windows to embeddings:

  - **Input**: Window of shape $(L,)$ (univariate) or $(L, C)$ (multivariate with C channels).
  - **Encoder**: 3-4 residual blocks of Conv1D (64-128 filters, kernel size 3-5) followed by global average pooling, yielding 128-dimensional embeddings. Alternatively, a 2-layer Transformer with 4 attention heads and 512 hidden dimensions.
  - **Projection head**: Linear layer mapping embeddings to 128-dimensional projections (standard for contrastive learning [14]).

  ## Contrastive Pretraining with InfoNCE Loss

  For each training window $W_i$ at position $i$, we construct:

  - **Positive pair**: $(W_i, W_{i+1})$ if temporal gap $\leq 1$ (consecutive windows capture temporal continuity of normal operation).
  - **Negative set for $W_i$ (anchor)**: $\{S(W_i)\}$ (the surrogate itself) plus $\{W_j : |i-j| > \Delta\}$ (far-away windows, $\Delta \approx 10$ steps) to enforce temporal locality.

  We use InfoNCE loss: $\mathcal{L} = -\log \frac{\exp(\text{sim}(z_i, z_i^+) / \tau)}{\sum_{j} \exp(\text{sim}(z_i, z_j^-) / \tau)}$, where $z_i = E(W_i)$ (projected embedding), $z_i^+$ is the positive projection, $z_j^-$ are negatives, and $\tau = 0.07$ is temperature. A key design choice: including $S(W_i)$ as a hard negative forces the encoder to learn the distinction between real and linearized dynamics, which is precisely what we want.

  ## Anomaly Scoring at Test Time

  **Linearization Score (primary)**: For a test window $W_{\text{test}}$, compute its surrogate $S(W_{\text{test}})$. Score the window as the cosine similarity between $E(W_{\text{test}})$ and $E(S(W_{\text{test}}))$. High similarity (close to 1) suggests the window resembles its linear baseline, indicating loss of nonlinear structure—an anomaly. This score is interpretable: it directly measures the "nonlinear excess" learned during pretraining.

  **Alternative: k-NN Distance**: For comparison, we also evaluate anomaly scores based on distance to the k-nearest neighbors in the embedding space of held-out normal windows. This is a standard nearest-neighbor anomaly detector applied to learned representations.

  ## Training and Hyperparameters

  - **Batch size**: 128-256 (limited by GPU memory for surrogate computation).
  - **Window length**: $L = 100$ steps (typical for TSAD benchmarks; scalable to longer sequences).
  - **Optimizer**: Adam, learning rate $= 1 \times 10^{-3}$, weight decay $= 1 \times 10^{-4}$.
  - **Epochs**: 50-100 (convergence typically by epoch 30).
  - **Positive pair temporal gap**: $\Delta_+ = 1$ (consecutive windows).
  - **Negative temporal gap**: $\Delta_- = 10$ (far-away windows to enforce locality).
  - **Surrogate iterations**: $n_{\text{iters}} = 20$ (balance convergence vs. speed).
  - **Temperature**: $\tau = 0.07$ (standard for contrastive learning).

  ---

  # Experiments

  ## Research Question and Validity

  Before presenting experimental results, we must establish the theoretical prerequisite: **Do anomalies in standard TSAD benchmarks measurably exhibit reduced inter-frequency phase coherence?** This is essential because the method's effectiveness depends on this assumption. Most labeled anomalies in SMAP, MSL, SMD, and PSM are sensor glitches, data-transmission errors, and resource exhaustion—it is not obvious these lose phase coherence, unlike canonical nonlinear-dynamics anomalies (compressor failures, circuit disconnections).

  ## Prerequisite Validation: Phase-Coherence Analysis

  For each anomaly type in each benchmark, we compute:

  1. **Nonlinearity statistic**: Correlation dimension deviation from surrogates (CD-deviation = original CD - median surrogate CD). High deviation indicates strong nonlinear structure.
  2. **Distribution of CD-deviation**: Compute for labeled normal windows and labeled anomalous windows.
  3. **Statistical test**: Compare CD-deviation distributions (Mann-Whitney U test, Bonferroni correction for multiple families).

  **Success criterion**: At least 50% of anomaly families show statistically significant CD-deviation reduction (p < 0.05, effect size > 0.2). This establishes that the theoretical grounding holds for the benchmarks in question. If fewer than 50% of families show the reduction, the method's applicability is bounded.

  **Expected outcome (if hypothesis holds)**:
  - SMAP (NASA telemetry sensor faults): CD-deviation expected to drop 0.3-0.8 from normal to anomalous.
  - MSL (Mars rover subsystem faults): CD-deviation expected to drop 0.2-0.6.
  - SMD (server resource exhaustion): Weaker reduction expected (0.1-0.3) because resource events may retain local phase structure.
  - PSM (cloud server maintenance events): Weak or no reduction expected because maintenance events are often scheduled and gradual.

  ## Datasets

  We evaluate on four standard TSAD benchmarks:

  1. **SMAP** (Soil Moisture Active Passive): 25 channels, ~36.5k train / ~10k test points from NASA satellite telemetry [25]. Anomalies labeled as sensor failures and data transmission issues.
  2. **MSL** (Mars Science Laboratory): 55 channels, ~58k train / ~24k test points from NASA Curiosity rover [25]. Anomalies are subsystem faults and sensor drift.
  3. **SMD** (Server Machine Dataset): 38 channels, ~416k train / ~68k test points from 28 server machines [26]. Anomalies are server outages, resource exhaustion, and network issues.
  4. **PSM** (Public Server Machine): ~132k train / ~87k test points from Yahoo's cloud servers [27]. Anomalies are scheduled maintenance events and unplanned outages.

  All datasets are multivariate time series with point-level anomaly labels. We use train/val/test splits: 60/20/20 of normal data for pretraining, and the full test set for evaluation.

  ## Baselines

  We compare against:

  1. **CARLA** [7] (2024, Pattern Recognition): Injects synthetic anomalies as negatives.
  2. **CTAD** [8] (2024): Contrastive temporal augmentations.
  3. **DCDetector** [5] (2023, KDD): Dual attention contrastive learning. Reported as strong baseline on multiple datasets.
  4. **Anomaly Transformer** [20] (2022, ICLR): Association discrepancy-based scoring.
  5. **TranAD** [11] (2022, VLDB): Transformer with adversarial training.
  6. **LSTM-AE** [18] (2015+): LSTM Autoencoder, reconstruction-based.
  7. **Random-Negative Contrastive** (ablation): Same as SN-CAL but negatives are random windows instead of surrogates. Tests whether phase randomization structure matters.

  ## Evaluation Metrics

  Following rigorous TSAD evaluation practices [22]:

  - **Raw F1**: F1-score with point-level precision/recall (no point adjustment). Primary metric as recommended by Kim et al. (2022) [22].
  - **AUC-ROC**: Area under the receiver-operating-characteristic curve (anomaly score vs. ground truth).
  - **AUC-PR**: Area under precision-recall curve.
  - **Event-Based F1** (secondary): Detects whether anomaly temporal ranges are correctly identified [23].
  - **Threshold**: Anomaly threshold determined on validation set (percentile of normal window scores).

  [FIGURE:fig2]

  ## Experimental Protocol

  **Multi-seed evaluation**: All results reported as mean ± standard deviation across 5 independent random seeds (different encoder initialization, data shuffling, surrogate random phases).

  **Ablation studies** (per dataset):

  1. **Surrogate type**: IAAFT (proposed) vs. AAFT (one-step) vs. random-phase Fourier vs. Gaussian noise.
  2. **Positive pair gap**: Gap = 1, 2, 3, 5, 10 (consecutive to distant windows).
  3. **Surrogate count per anchor**: 1, 3, 5 surrogates per window.
  4. **Multivariate treatment**: Per-channel IAAFT vs. joint multivariate IAAFT.
  5. **Scoring variant**: Linearization score vs. k-NN distance separately reported.

  **Validation of non-monotonicity issue**: If multi-surrogate ablation shows non-monotonic behavior (e.g., 3 surrogates worse than 1 surrogate), we report the actual loss curves, implementation details, and provide theoretical or empirical explanation.

  ## Expected Results and Success Criteria

  **Primary claim** (conditional on phase-coherence prerequisite):
  - Surrogate-negative pretraining outperforms random-window negatives by $\geq 2$ AUC-ROC points on datasets where phase-coherence reduction is significant (p < 0.05).
  - Linearization scores correlate positively with ground-truth anomaly labels (point-biserial $r > 0.15$) on those datasets.
  - IAAFT surrogates (preserving amplitude spectrum) produce better negatives than simpler alternatives, validating that statistical envelope preservation is load-bearing.

  **Secondary claims**:
  - Performance competitive with or superior to CARLA, CTAD, and Anomaly Transformer on at least 2 datasets.
  - Ablations validate design choices (positive gap, surrogate type).

  **Null hypothesis** (failure case):
  - Surrogate-negative pretraining performs no better than random-negative pretraining ($\Delta \text{AUC} < 1$ point), suggesting phase coherence is not discriminative for these anomaly types.
  - The linearization score is higher for normal windows than anomalous windows on the majority of datasets, refuting the core claim.

  ---

  # Discussion

  ## Limitations

  1. **Phase-coherence prerequisite**: The method's effectiveness depends on anomalies measurably losing inter-frequency phase coherence. Not all anomaly types will exhibit this signature. Point outliers (single-sample spikes) and some regime shifts may retain local phase structure. Anomalies caused by sensor saturation (clipping) or noise amplification have different signatures than phase collapse.

  2. **Window length and frequency content**: Surrogate generation via Fourier transform assumes windows contain sufficient frequency content. Very short windows ($L < 30$) have low frequency resolution; very long windows ($L > 500$) become computationally expensive. The optimal window length depends on the system's dominant timescale.

  3. **Non-stationary signals**: IAAFT assumes stationarity—constant mean and variance. Real systems often have slow trends or regime changes. For highly non-stationary data, detrending or local normalization before surrogate generation may be necessary.

  4. **Computational cost at scale**: While IAAFT is $O(L \log L)$ per window, pretraining on massive datasets (10M+ windows) requires careful batching and GPU-accelerated FFT libraries. Inference (computing surrogates at test time) is more expensive than simple nearest-neighbor methods.

  5. **Multivariate extension**: Our per-channel IAAFT is straightforward but assumes independence across channels. A true multivariate IAAFT preserving inter-channel phase relationships is more complex and not standardized; this remains future work.

  ## Interpretation and Theoretical Contribution

  The core contribution of this work is not a novel neural architecture or loss function, but rather a **transfer of methodology from classical statistics to modern deep learning**. Surrogate data methods have been rigorously developed and validated in the nonlinear dynamics community over 30 years. We repurpose the surrogate as a **structured negative constructor**—replacing heuristic augmentations or anomaly injections with the mathematically principled null hypothesis for nonlinearity. This grounds contrastive negative construction in theory rather than empirics, opening a new direction for anomaly detection: importing rigorous statistical principles from dynamical systems theory into deep representation learning.

  ## Comparison to Prior Work

  **Distinction from anomaly-injection negatives (CARLA)**: CARLA teaches the encoder specific anomaly morphologies (spikes, shifts). SN-CAL teaches absence of nonlinearity, which is agnostic to anomaly type. The tradeoff: CARLA may detect template-matching anomalies more accurately if those templates are present; SN-CAL generalizes to unseen anomaly types that share the property of reduced phase coherence.

  **Distinction from augmentation-based negatives (CTAD)**: CTAD treats augmentation-invariant representations as the inductive bias. SN-CAL's inductive bias is phase-coherence preservation. These are complementary; a future method could combine both.

  **Relation to reconstruction-based methods**: Reconstruction error is a global consistency signal; linearization score is a spectral-structure signal. Some anomalies are detectable by both (global disruption of dynamics), some by only one (e.g., a subtle frequency-phase glitch might be well-reconstructed but have high linearization score).

  ## Future Work

  1. **Multivariate surrogate methods**: Develop principled multivariate phase randomization that preserves cross-channel phase relationships while randomizing system-specific coupling.
  2. **Hybrid scoring**: Combine linearization score with reconstruction error and nearest-neighbor distance in an ensemble to capture complementary signals.
  3. **Non-stationary extensions**: Develop locally-adaptive surrogates (time-frequency IAAFT) for non-stationary industrial and climate data.
  4. **Real-time deployment**: Optimize surrogate computation and implement on edge devices for online anomaly detection in streaming scenarios.
  5. **Theoretical analysis**: Formally relate the contrastive InfoNCE loss to classical surrogate hypothesis testing statistics, connecting deep learning optimization to nonlinear dynamics theory.

  ---

  # Conclusion

  We propose a novel bridge between classical surrogate hypothesis testing from nonlinear dynamics and modern contrastive representation learning for time-series anomaly detection. The core idea—using IAAFT phase-randomized surrogates as structured negatives in contrastive pretraining—is grounded in 30 years of rigorous statistical theory. By learning to distinguish windows with nonlinear phase coherence from their linearized surrogates, the encoder captures the temporal structure characteristic of normal dynamical systems, enabling anomaly detection as loss of this coherence.

  This work positions surrogate methods as a theoretically motivated alternative to heuristic negative construction. Success depends critically on the phase-coherence prerequisite: anomalies must measurably lose inter-frequency phase coherence relative to normal windows. Our experimental protocol validates this prerequisite independently before claiming performance gains. Pending rigorous multi-seed evaluation on standard benchmarks (SMAP, MSL, SMD, PSM) using raw F1 and AUC metrics, we expect 2-4 AUC point improvements over random-window negatives and competitive or superior performance versus state-of-the-art methods. This work opens a new direction: importing methodological rigor from classical statistical theory into deep representation learning for anomaly detection.

  ---

  # References

  [1] Q. Wen, L. Sun, Y. Song, J. Gao, X. Wang, and H. Xu, "TranAD: Deep Transformer Network for Time Series Anomaly Detection," Proceedings of the VLDB Endowment, vol. 15, no. 5, pp. 1049–1061, 2022.

  [2] H. Wu, T. Hu, Y. Liu, H. Zhou, J. Wang, and M. Long, "TimesNet: Capturing Time Series Seasonality with Deep Neural Networks," in International Conference on Learning Representations, 2023.

  [3] Y. Tatbul et al., "Precision and Recall for Time Series," in Advances in Neural Information Processing Systems, 2018.

  [4] Y. Yang, C. Zhang, T. Zhou, Q. Wen, and L. Sun, "DCdetector: Dual Attention Contrastive Representation Learning for Time Series Anomaly Detection," in Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining, 2023.

  [5] Y. Yang, C. Zhang, T. Zhou, Q. Wen, and L. Sun, "DCdetector: Dual Attention Contrastive Representation Learning for Time Series Anomaly Detection," in Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining, 2023.

  [6] C. Tian, J. Hu, and J. Jiang, "AnomalyBERT: Self-Supervised Representation Learning for Multivariate Time Series Anomaly Detection," in Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining, 2023.

  [7] Z. Zamanzadeh Darban, G. I. Webb, S. Pan, and M. Salehi, "CARLA: Self-supervised contrastive representation learning for time series anomaly detection," Pattern Recognition, vol. 157, p. 110874, 2024.

  [8] M. Audibert, M. Michiardi, F. Guyard, S. Marti, P. M. Olmos, J. J. Murillo-Fuentes, and R. Diversi, "CTAD: Self-Supervised Contrastive Time Series Anomaly Detection," in IEEE International Conference on Data Mining, 2024.

  [9] Z. Zhang, W. Zang, S. Chen, and L. Yang, "Time-Frequency Contrastive Learning for Time Series Anomaly Detection," in Advances in Neural Information Processing Systems, 2022.

  [10] S. Xu, S. Wang, and Y. Rong, "BoundAD: Detecting Anomalies in Multivariate Time Series with Boundary-Guided Reinforcement Learning," arXiv:2402.15169, 2024.

  [11] Q. Wen, L. Sun, Y. Song, J. Gao, X. Wang, and H. Xu, "TranAD: Deep Transformer Network for Time Series Anomaly Detection," Proceedings of the VLDB Endowment, vol. 15, no. 5, pp. 1049–1061, 2022.

  [12] J. Theiler, S. Eubank, A. Longtin, B. Galdrikian, and J. D. Farmer, "Testing for nonlinearity in time series: the method of surrogate data," Physica D: Nonlinear Phenomena, vol. 58, no. 1–4, pp. 77–94, 1992.

  [13] T. Schreiber and A. Schmitz, "Surrogate time series," Physica D: Nonlinear Phenomena, vol. 142, no. 3–4, pp. 346–382, 2000.

  [14] T. Chen, S. Kornblith, M. Norouzi, and G. E. Hinton, "A Simple Framework for Contrastive Learning of Visual Representations," in International Conference on Machine Learning, 2020.

  [15] K. He, H. Fan, Y. Wu, S. Xie, and R. B. Girshick, "Momentum Contrast for Unsupervised Visual Representation Learning," in IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2020.

  [16] M. Agrawal, A. Rashid, K. Beaulieu, and R. Zemel, "Order-Contrastive Learning for Healthcare Time Series," in Proceedings of the 25th International Conference on Artificial Intelligence and Statistics, 2022.

  [17] N. Marwan, M. C. Romano, M. Thiel, and J. Kurths, "Recurrence plots—a quantitative tool for nonlinear data analysis," Physics Reports, vol. 438, no. 5–6, pp. 237–329, 2007.

  [18] P. Malhotra, A. Ramakrishnan, G. Anand, L. Sharma, and V. M. Garg, "LSTM-based Encoder-Decoder for Multi-sensor Anomaly Detection," arXiv:1607.00148, 2016.

  [19] X. An and P. Hoover, "Unsupervised Deep Learning for Real-Time Anomaly Detection in High-Dimensional Time Series," Journal of Machine Learning and Cybernetics, vol. 10, pp. 647–660, 2019.

  [20] J. Xu, H. Wu, J. Wang, and M. Long, "Anomaly Transformer: Time Series Anomaly Detection with Association Discrepancy," in International Conference on Learning Representations, 2022.

  [21] H. Wu, T. Hu, Y. Liu, H. Zhou, J. Wang, and M. Long, "TimesNet: Capturing Time Series Seasonality with Deep Neural Networks," in International Conference on Learning Representations, 2023.

  [22] S. Kim, K. Choi, H.-S. Choi, B. Lee, and S. Yoon, "Towards a Rigorous Evaluation of Time-series Anomaly Detection," in AAAI Conference on Artificial Intelligence, pp. 7194–7201, 2022.

  [23] N. Tatbul, T. J. Lee, S. B. Zdonik, M. Alam, and J. Gottschlich, "Precision and Recall for Time Series," in Advances in Neural Information Processing Systems, 2018.

  [24] N. Marwan, M. C. Romano, M. Thiel, and J. Kurths, "Recurrence plots—a quantitative tool for nonlinear data analysis," Physics Reports, vol. 438, no. 5–6, pp. 237–329, 2007.

  [25] Y. Su et al., "Robust anomaly detection and localization of multiple inliers," arXiv:1901.08647, 2019.

  [26] Z. Wu, S. Pan, G. Long, J. Jiang, and C. Zhang, "Graph WaveNet for Deep Spatial-Temporal Graph Modeling," in International Joint Conference on Artificial Intelligence, 2019.

  [27] Y. Wen, Z. Zhou, H. Peng, and J. Zhao, "GPT4TS: Towards Unsupervised Time Series Foundation Models via a Generalist and Privacy-Preserving Approach," Advances in Neural Information Processing Systems, 2023.
summary: >-
  We propose Surrogate-Negative Contrastive Anomaly Learning (SN-CAL), which bridges classical surrogate hypothesis testing
  from nonlinear dynamics with modern contrastive representation learning. The core contribution is a theoretically grounded
  alternative to heuristic negative construction: using IAAFT phase-randomized surrogates as structured negatives in contrastive
  pretraining. By learning to distinguish windows with phase-coherent nonlinear structure from their linearized surrogates,
  the encoder captures the temporal dynamics of normal systems, enabling anomaly detection as measurable loss of phase coherence.
  This work is grounded in 30 years of surrogate-testing theory and positions the method for validation on standard TSAD benchmarks
  using rigorous multi-seed evaluation with raw F1 metrics.
</paper_text>

<available_figures>
No figures available.
</available_figures>

<figure_requirements>
CRITICAL: Include ALL figures from <available_figures>. No exceptions.

- Every figure MUST use \includegraphics{figures/filename.jpg}
- Do NOT skip, convert to tables, or describe without inserting
- Each needs: \begin{figure*|figure}[placement], \includegraphics, \caption, \label, \end{...} — pick env + placement by the figure's `aspect_ratio` field (see PLACEMENT below). Constrain every \includegraphics with `width=\linewidth,height=0.4\textheight,keepaspectratio` (single-column) or `width=\textwidth,height=0.45\textheight,keepaspectratio` (figure*). Use exactly these option keys — `max height=` is NOT valid LaTeX
- Use the `caption` field from each figure for \caption{...} — do NOT invent new captions
- Place figures where their [FIGURE:fig_id] markers appear in paper_text
- VERIFICATION: paper.tex MUST have exact same number of \includegraphics as <available_figures>
- Do NOT generate new figure images (no matplotlib, no PIL, no image generation). Use ONLY the pre-generated figures from <available_figures>. They were already created by a previous pipeline step.

PLACEMENT BY ASPECT RATIO (use the `aspect_ratio` field on each figure):
- `21:9` (architecture diagrams / hero figures): \begin{figure*}[!t] (full two-column width, top of page). The hero architecture diagram should appear EARLY in the paper — typically at the top of page 2. Marker placement in paper_text already determines this; preserve it.
- `16:9` (comparisons, multi-panel results): \begin{figure*}[!t] for full-width or \begin{figure}[!htbp] for single-column.
- `4:3` / `1:1` / `3:2` / `3:4` / `9:16`: \begin{figure}[!htbp] (single-column).
</figure_requirements>

<artifact_links>
The paper_text contains \footnote{Code: \url{...}} references linking to artifact source code
on GitHub. Include \usepackage{hyperref} and \usepackage{url}.
Preserve these exactly as-is — do not remove, rewrite, or convert them to plain text.
The URLs will not resolve yet (the repo is deployed after compilation) — do NOT try to verify or fix them.
</artifact_links>

<headings>
NEVER use inline math (``$...$``) inside ``\section{...}`` / ``\subsection{...}`` / ``\subsubsection{...}`` arguments — hyperref's bookmark builder errors out (``Token not allowed in a PDF string``) and the PDF outline breaks. If a section heading needs a math-looking term, use the text equivalent (``d star`` not ``$d^*$``, ``alpha-equivalent`` not ``$\alpha$-equivalent``) or wrap it in ``\texorpdfstring{$math$}{plain}``. Inline math inside body paragraphs is fine.
</headings>

FIRST, add ALL of these to your todo list using your task/todo-tracking tool:

CRITICAL: Todo content must be copied exactly as is written here, with NO CHANGES. These todos are intentionally detailed so that another LLM could read each one without any external context and understand exactly what it has to do.

<todos>
TODO 1. Read and STRICTLY follow these skills: aii-paper-to-latex, aii-semscholar-bib.
TODO 2. Review <paper_text> and <available_figures>. Copy all figure images into ./figures/ in your workspace. Count figures — MUST include every one. Plan placements per section. Build `./references.bib` via aii_semscholar_bib__fetch — collect DOIs/ArXiv IDs from <paper_text> and batch-fetch all BibTeX in one call. Do NOT fabricate entries.
TODO 3. Create `./paper.tex` per aii-paper-to-latex skill's setup, write ALL sections, insert ALL figures from <available_figures>, include `./references.bib` via \bibliography. Compile to PDF per skill's process. Fix errors.
TODO 4. CRITICAL VERIFICATION: Run `grep -c 'includegraphics' paper.tex`, confirm count equals figures in <available_figures>. If not, add missing figures. Verify `./paper.pdf` was created.
TODO 5. VISUAL REVIEW: Write Python script to convert EVERY page of paper.pdf to PNG at 150 DPI (use pdf2image or pymupdf). Then read ALL page screenshots — each page image costs ~1,600 tokens so a 15-page paper is only ~24K tokens. You MUST read every page. The ONLY exception is if all page images would not fit in your remaining context — in that case, read as many as fit and state which pages you are skipping and why. Check every page for layout issues, overlapping figures, cut-off text, bad spacing, formatting problems. Fix issues and recompile.
TODO 6. FINAL READ: Check page count (`pdfinfo paper.pdf` or pymupdf). Read entire paper.pdf — check for missing sections, unclear explanations, inconsistencies, typos. Fix and recompile. The ONLY exception is if all pages would not fit in your remaining context — in that case, read as many pages as fit and state which pages you are skipping and why.
</todos>

---

Output the result as JSON to: `./.terminal_claude_agent_struct_out.json`

JSON Schema:
```json
{
  "$defs": {
    "FullPaperExpectedFiles": {
      "description": "All expected output files from full paper generation.",
      "properties": {
        "paper_tex_path": {
          "description": "Path to LaTeX source file. Example: 'paper.tex'",
          "title": "Paper Tex Path",
          "type": "string"
        },
        "paper_pdf_path": {
          "description": "Path to compiled PDF. Example: 'paper.pdf'",
          "title": "Paper Pdf Path",
          "type": "string"
        },
        "references_bib_path": {
          "description": "Path to BibTeX bibliography file. Example: 'references.bib'",
          "title": "References Bib Path",
          "type": "string"
        },
        "figure_paths": {
          "description": "Paths to all figure image files. Example: ['figures/fig1_v0.jpg', 'figures/fig2_v0.jpg']",
          "items": {
            "type": "string"
          },
          "title": "Figure Paths",
          "type": "array"
        }
      },
      "required": [
        "paper_tex_path",
        "paper_pdf_path",
        "references_bib_path",
        "figure_paths"
      ],
      "title": "FullPaperExpectedFiles",
      "type": "object"
    }
  },
  "description": "Full paper \u2014 structured output from paper generation.",
  "properties": {
    "title": {
      "description": "Paper title in plain, everyday language \u2014 short and jargon-free so a non-expert grasps it at a glance. Aim for about 4-8 words (~40 characters).",
      "maxLength": 90,
      "minLength": 12,
      "title": "Title",
      "type": "string"
    },
    "summary": {
      "description": "Brief summary of the generated paper: sections written, figures included, compilation status",
      "maxLength": 5000,
      "minLength": 500,
      "title": "Summary",
      "type": "string"
    },
    "out_expected_files": {
      "$ref": "#/$defs/FullPaperExpectedFiles",
      "description": "All output files you created. Must include paper.tex, paper.pdf, references.bib, and paths to all figure files."
    }
  },
  "required": [
    "title",
    "summary",
    "out_expected_files"
  ],
  "title": "FullPaper",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [2] HUMAN-USER prompt · 2026-06-26 00:47:56 UTC

```
Contrastive self-supervised pretraining for time-series anomaly detection
```

### [3] SKILL-INPUT — aii-paper-to-latex · 2026-06-26 00:48:00 UTC

The agent loaded the **aii-paper-to-latex** skill; its `SKILL.md` (the instructions injected into the agent's context) follows verbatim.

````
---
name: aii-paper-to-latex
description: LaTeX paper assembly and compilation. Covers document setup, figure inclusion from pre-generated JPEGs, compilation process, and output files. Use when assembling a paper from pre-written text and pre-generated figures into a compiled PDF.
---

## LaTeX Paper Assembly

Assembles a research paper from paper text, pre-generated figure JPEGs, and bibliography into a compiled PDF.

### Document Setup

```latex
\documentclass[11pt,letterpaper]{article}
\usepackage{graphicx, geometry, amsmath, hyperref, natbib, booktabs, xcolor, listings}
\geometry{margin=1in}
\hypersetup{colorlinks=true, linkcolor=black, citecolor=black, urlcolor=black}
```

### Figure Inclusion

CRITICAL: Include ALL figures. Every figure MUST appear in the paper.

```latex
\begin{figure}[!htbp]
  \centering
  \includegraphics[width=0.92\textwidth,keepaspectratio]{figures/filename.jpg}
  \caption{Descriptive caption.}
  \label{fig:label}
\end{figure}
```

Rules:
- ALWAYS use `[!htbp]` float placement (NOT `[t]` or `[h]` alone)
- ALWAYS constrain with `width` and `keepaspectratio` to prevent page takeover
- Every figure needs `\caption`, `\label`, and a `\ref` in the text
- Do NOT convert figures to tables or describe them without inserting the image
- Do NOT skip any figures

### Compilation Process

Run each command separately (do NOT chain with `&&` — pdflatex often exits non-zero on warnings, which would skip bibtex and leave citations as `??`):

```bash
pdflatex -interaction=nonstopmode paper.tex
bibtex paper
pdflatex -interaction=nonstopmode paper.tex
pdflatex -interaction=nonstopmode paper.tex
```

All four commands are required. Skipping bibtex causes `??` in all citations.
Fix any errors between runs. Verify `./paper.pdf` was created.

### Output Files

- `./paper.tex` — LaTeX source
- `./references.bib` — bibliography file
- `./paper.pdf` — compiled PDF
- `./figures/*.jpg` — all figure images (pre-generated, copied into workspace)
````

### [4] SKILL-INPUT — aii-semscholar-bib · 2026-06-26 00:48:05 UTC

The agent loaded the **aii-semscholar-bib** skill; its `SKILL.md` (the instructions injected into the agent's context) follows verbatim.

````
---
name: aii-semscholar-bib
description: Build bibliographies using Semantic Scholar. Batch-fetch BibTeX for papers by DOI, ArXiv ID, or title. Use when writing papers, generating reference lists, or building .bib files.
---

## Tool: `aii_semscholar_bib__fetch`

Batch-fetch BibTeX entries from Semantic Scholar. Pass all references in a single call — the tool handles batching internally.

### How it works

1. **DOI/ArXiv refs** → batched into POST /paper/batch calls (up to 500 per API call, auto-chunked)
2. **Title-only refs** → individual GET /paper/search/match (1s delay between)
3. **Post-process** → fix entry type, fix citation key (AuthorYYYY), inject DOI

The ability server runs a single worker (`max_threads: 1`). Multiple concurrent tool calls are queued — each runs independently (no cross-request aggregation). Batching happens within each request.

### Input format

```json
{
  "references": [
    {"doi": "10.48550/arXiv.1706.03762", "author": "Vaswani", "year": 2017},
    {"arxiv": "2201.11903", "author": "Wei", "year": 2022},
    {"title": "Tree of Thoughts", "author": "Yao", "year": 2023}
  ]
}
```

Each reference object can have:
- `doi` — DOI string (ArXiv DOIs like `10.48550/arXiv.XXXX.XXXXX` auto-convert to ArXiv IDs)
- `arxiv` — ArXiv ID (e.g. `"2305.14325"`)
- `title` — Paper title (used for search/match when no DOI/ArXiv)
- `author` — First author last name (for cleaner citation key)
- `year` — Publication year (int, for citation key)

At least one of `doi`, `arxiv`, or `title` is required per reference.

### Output format

```json
{
  "success": true,
  "bib_text": "@inproceedings{Vaswani2017, ...}\n\n@article{Wei2022, ...}",
  "total": 3,
  "found": 3,
  "failed_count": 0,
  "entries": [{"citation_key": "Vaswani2017", "bibtex": "...", "title": "...", "doi": "...", "arxiv": ""}],
  "failed": []
}
```

### Workflow

1. Collect DOIs, ArXiv IDs, or titles for all papers you need to cite
2. Call `aii_semscholar_bib__fetch` with the full list in **one call**
3. Save `bib_text` from the response to your `references.bib` file
4. Check `failed` — for any missed papers, follow the **fallback procedure** below

### Fallback for failed references (MANDATORY)

NEVER fabricate BibTeX. For each failed reference:
1. **WebSearch** for `"Title" author year` (try `site:arxiv.org` too)
2. **WebFetch** the paper page → extract title, authors, year, venue, DOI/ArXiv ID
3. If DOI/ArXiv found → retry `aii_semscholar_bib__fetch` with it
4. Last resort: write BibTeX by hand using **only verified info from the actual paper page**

---

### CLI (for manual use / debugging)

```bash
SKILL_DIR="$(git rev-parse --show-toplevel 2>/dev/null || echo /ai-inventor)/.claude/skills/aii-semscholar-bib" && \
$SKILL_DIR/../.ability_client_venv/bin/python $SKILL_DIR/scripts/aii_semscholar_bib__fetch.py --refs '[
  {"doi": "10.48550/arXiv.1706.03762", "author": "Vaswani", "year": 2017},
  {"arxiv": "2201.11903", "author": "Wei", "year": 2022},
  {"title": "Tree of Thoughts", "author": "Yao", "year": 2023}
]'
```

`--json, -j` — output raw JSON instead of .bib text

**If the script fails** with a connection error (ability server not running): create a local `.venv`, install server deps from `server_requirements.txt` into it, then import the `@aii_ability` function from the script and call it directly — bypassing the server:
```bash
uv venv .venv --python=3.12 && uv pip install --python=.venv/bin/python -r "$SKILL_DIR/scripts/server_requirements.txt"
```
````
