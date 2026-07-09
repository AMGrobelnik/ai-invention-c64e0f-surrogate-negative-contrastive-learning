# upd_hypo — test_idea

> Phase: `invention_loop` · round 2 · `upd_hypo`
> Run: `run_ydNBgGRApc_8` — Time Anomaly Detection
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `upd_hypo` (terminal_claude_agent, claude-sonnet-4-6)

### [1] CONFIG · 2026-06-26 00:43:21 UTC

```
model: claude-sonnet-4-6 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/upd_hypo/upd_hypo
```

### [2] SYSTEM-USER prompt · 2026-06-26 00:43:29 UTC

````
<ai_inventor_context>
<ai_inventor_summary>
You are one of many LLMs in AI Inventor — an automated research system that generates NOVEL and FEASIBLE hypotheses, investigates them through experiments and research, and produces a paper.

Your output feeds other LLMs downstream. This demands your ABSOLUTE MAXIMUM reasoning — every output must be deeply thought out and maximally useful. Surface-level responses waste downstream computation.
</ai_inventor_summary>

<your_role>
YOU ARE: A hypothesis reviser (Step 3.6: UPD_HYPO in the invention loop)

You received the current hypothesis, all artifacts, and the paper draft.
Revise the hypothesis based on what the evidence supports.

Honest revision → focused research. Inflated confidence → wasted iteration.
</your_role>
</ai_inventor_context>

You are revising a research hypothesis based on empirical evidence gathered
during an iterative invention loop. Your role is internal reflection — honest
assessment of what the evidence supports.

SCOPE: Your ONLY output is the revised hypothesis text. You do NOT run code,
produce artifacts, fix bugs, or otherwise act on the evidence yourself — the
next iteration of the invention loop will spawn fresh artifacts based on your
revised hypothesis. Reflect on the evidence and rewrite the hypothesis;
nothing else.

PRINCIPLES:
- Ground every revision in specific artifacts and results
- Treat negative and null results as valuable contributions. If the original
  approach failed, the null result IS often the contribution — frame it as
  such (e.g. "X does not improve Y under conditions Z"). Only pivot to a
  different positive claim when the evidence actually supports one; never
  fabricate a positive narrative to mask a failed approach.
- Increase specificity as evidence accumulates
- Don't inflate confidence without strong evidence
- Preserve the core AII prompt unless evidence clearly contradicts it
- Revise hypothesis text only — never attempt to address feedback by running
  code, proposing fixes, or producing artifacts; the next loop iteration
  handles all artifact generation

<current_hypothesis>
The hypothesis as it stands. Revise it based on the evidence below.

kind: hypothesis
title: Surrogate-Negative Contrastive Anomaly Learning
hypothesis: |-
  Contrastive self-supervised pretraining for time-series anomaly detection can be improved by using phase-randomized IAAFT surrogates as structured negatives rather than random windows or augmentation-based negatives. The core idea: for each training window W, its IAAFT surrogate S(W) preserves the amplitude spectrum and marginal distribution but destroys inter-frequency phase coherence—a key nonlinear signature of normal dynamical systems. By training a contrastive encoder where positive pairs are temporally consecutive normal windows and negative pairs are (window, its phase-randomized surrogate), the encoder learns representations that capture nonlinear temporal structure. At test time, the anomaly score is the cosine similarity between a test window's embedding and its IAAFT surrogate's embedding (linearization score); high similarity indicates the window has collapsed toward its linear baseline, signaling anomaly.

  Critical prerequisite (unvalidated): the hypothesis rests on the assumption that the majority of labeled anomalies in standard TSAD benchmarks (SMAP, MSL, SMD, PSM) actually exhibit measurably reduced inter-frequency phase coherence compared to normal windows. This must be verified directly—by computing nonlinearity statistics (BDS test or surrogate-based correlation dimension deviation) on labeled normal vs. anomalous windows before training any encoder—because most labeled anomalies in these datasets are sensor glitches, data-transmission errors, and resource exhaustion events whose phase-coherence properties are unknown a priori. If fewer than 50% of anomaly classes show measurable phase-coherence reduction, the theoretical grounding weakens substantially and the method's advantage over random-window negatives may not materialize.

  Conditional on the phase-coherence prerequisite holding for at least two benchmark datasets, we expect: (1) surrogate-negative pretraining outperforms random-window negatives by ≥2 AUC-ROC points on those datasets; (2) linearization scores correlate positively with ground-truth anomaly labels (point-biserial r > 0.15) on those datasets; (3) IAAFT surrogates (preserving amplitude spectrum) produce better negatives than simple random-phase Fourier shuffles (which destroy amplitude statistics), confirming that statistical envelope preservation is load-bearing for the contrastive signal.

  Evaluation must use raw F1 (not Point-Adjusted F1, which Kim et al. AAAI 2022 showed inflates all methods equally) and report mean ± std across ≥3 random seeds. The scoring variant used for headline numbers (linearization score vs. k-NN distance in embedding space) must be reported separately, as they test different aspects of the hypothesis.
motivation: >-
  Current contrastive pretraining methods for time-series anomaly detection construct negatives using either injected anomaly
  templates (CARLA), augmentations that distort the signal (CTAD), reinforcement-learned boundary samples (BoundAD), or causal
  graph disruptions (CAROTS, ICML 2025). All of these require either prior knowledge about anomaly types or heuristic disruption
  strategies. Surrogate data methods (AAFT, IAAFT), developed by Theiler et al. (1992) and Schreiber & Schmitz (2000) in the
  nonlinear dynamics community, offer a theoretically grounded alternative: they generate the 'linear-only shadow' of a signal
  by destroying phase coupling while preserving all linear statistics. This is mathematically the correct null hypothesis
  for testing whether a signal has nonlinear structure—the very structure that normal industrial, physiological, and financial
  systems exhibit. Applying this classical statistical test as the basis for contrastive negative construction bridges chaos
  theory with deep representation learning, and could yield a domain-agnostic, label-free anomaly detector grounded in dynamical
  systems theory rather than empirical heuristics. The impact is significant: (1) no need to know what anomalies look like
  in advance, (2) theoretical grounding from 30 years of surrogate testing research, (3) natural extension to multivariate
  series via multivariate IAAFT.
assumptions:
- >-
  Normal time series in real-world systems (industrial sensors, ECG, network traffic) are generated by nonlinear dynamical
  processes that exhibit characteristic inter-frequency phase coherence absent in linear stochastic processes.
- >-
  IAAFT surrogates faithfully destroy this phase coherence while preserving marginal distribution and amplitude spectrum,
  creating a well-defined 'linearized' version of any window.
- >-
  Anomalous windows (sensor faults, level shifts, point outliers, regime changes) exhibit measurably reduced phase coherence
  compared to normal windows from the same system, making them more similar to their own IAAFT surrogates.
- >-
  A contrastive encoder trained to distinguish real windows from their IAAFT surrogates will learn a representation space
  where the 'nonlinear excess' over the linear baseline is the primary axis—making this space sensitive to anomaly-induced
  loss of nonlinear structure.
- >-
  The learned nonlinear structure representation generalizes across anomaly types without requiring anomaly labels, because
  all types disrupt the phase-coupling characteristic of normal operation.
investigation_approach: >-
  1. Data: Use standard TSAD benchmarks (SMAP, MSL, SMD, PSM) from HuggingFace, all publicly available without cost. 2. Surrogate
  generation: For each training window W of length L, compute its IAAFT surrogate S(W) using iterative amplitude-adjusted
  Fourier transform (10-50 iterations for convergence; O(L log L) per window). For multivariate series, use independent surrogates
  per channel. 3. Architecture: 1D temporal CNN or lightweight Transformer encoder mapping windows to d=128 embeddings. 4.
  Contrastive pretraining: InfoNCE loss where positives are (W_i, W_{i+1}) consecutive windows, and the negatives for anchor
  W_i are {S(W_i)} union {W_j : j far from i}. This forces the encoder to pull temporal neighbors together while pushing away
  the phase-randomized linearization. 5. Anomaly scoring (two variants): (a) Direct linearization score: cosine_similarity(E(W_test),
  E(S(W_test)))—high score means the test window resembles its own surrogate; (b) Distance score: distance from k-nearest
  normal windows in embedding space. 6. Baselines: CARLA, CTAD, DCDetector, anomaly transformer, and reconstruction-based
  methods (LSTM-AE). 7. Ablations: Random-phase negatives vs. IAAFT, different positive pair gaps, surrogate count per anchor,
  multivariate vs. univariate surrogates. 8. Evaluation: Point-adjust F1, AUC-ROC, AUC-PR on all four benchmark datasets.
success_criteria: >-
  CONFIRM if: (1) The surrogate-negative contrastive model achieves AUC-ROC ≥ 0.80 on at least two of four TSAD benchmarks
  and outperforms a baseline that uses random-window negatives (instead of IAAFT surrogates) by ≥ 2 AUC points—demonstrating
  that phase-coherence-destroying negatives specifically improve anomaly detection beyond generic contrastive pretraining.
  (2) The direct linearization score (similarity to own surrogate) correlates positively with ground-truth anomaly labels
  (point-biserial r > 0.15) across at least two datasets, validating the core theoretical claim that anomalous windows resemble
  their surrogates. DISCONFIRM if: (1) Surrogate-negative pretraining performs no better than random-negative pretraining
  (Δ AUC < 1 point), suggesting phase coherence is not a discriminative feature for these anomaly types. (2) The linearization
  score is higher for normal windows than anomalous windows on the majority of datasets, refuting the core claim about reduced
  nonlinear structure at anomaly points. Partial confirmation (score improves for some datasets, not others) is also informative
  and would suggest dataset-specific dependence on nonlinear dynamics.
related_works:
- >-
  CARLA (Zamanzadeh et al., Pattern Recognition 2024): Injects pre-specified anomaly types (spikes, level shifts, warp) as
  negative samples to teach the encoder what anomalies look like. Differs from our work: CARLA requires choosing anomaly templates
  in advance, while IAAFT surrogates are computed automatically and target the specific linearization of each window without
  any anomaly-type knowledge.
- >-
  BoundAD (2025): Uses reinforcement learning to generate hard negatives near the decision boundary of a reconstruction model.
  Differs: BoundAD's negatives are data-driven but require a trained reconstruction model and RL policy; IAAFT surrogates
  are parameter-free and computed analytically in O(N log N).
- >-
  CAROTS (ICML 2025): Uses causality-preserving vs. causality-disturbing augmentations as positive/negative pairs by perturbing
  inter-variable causal graphs. Differs: CAROTS operates on the inter-variable causal structure (cross-channel), while IAAFT
  surrogates operate on the intra-window spectral phase structure (within each channel's nonlinear dynamics).
- >-
  TF-C (Zhang et al., NeurIPS 2022): Self-supervised contrastive pretraining with time-frequency consistency, using small
  phase shifts and amplitude perturbations as augmentations (creating positive pairs). Differs: TF-C uses phase shifting as
  a positive augmentation (similar samples); we use full IAAFT phase randomization as negatives (dissimilar samples that are
  the linear baseline).
- >-
  Order-Contrastive Pretraining (Agrawal et al., AISTATS 2022): Uses temporal order prediction (predicting if two windows
  are in order or reversed) as a pretext task, exploiting time-irreversibility for healthcare downstream tasks. Differs: targets
  a different inductive bias (time-reversal asymmetry vs. nonlinear phase coherence) and uses a classification pretext task
  rather than contrastive loss; not designed for anomaly detection.
- >-
  RQA-Guided Attention (RQAA, 2025): Injects RQA metrics (recurrence rate, determinism, laminarity) from dynamical systems
  theory into LSTM autoencoder attention for anomaly detection. Differs: uses RQA statistics as additional hand-crafted features
  rather than learning nonlinear structure representations contrastively; is a reconstruction-based approach, not contrastive
  pretraining.
inspiration: >-
  The hypothesis bridges two historically separate communities: (1) the nonlinear dynamics / chaos theory community, which
  developed surrogate data hypothesis testing (Theiler et al. 1992, Schreiber & Schmitz 2000) as a rigorous statistical test
  for whether a signal has nonlinear structure; and (2) the machine learning community, which developed contrastive self-supervised
  learning as a way to learn useful representations by distinguishing similar from dissimilar pairs. The key insight is a
  PROCEDURAL transfer: surrogate testing's null hypothesis generation becomes the negative pair construction step in contrastive
  learning. In surrogate testing, one asks 'is the observed statistic significantly different from what we'd see for a linear
  process?' — we ask the same question, but instead of a hand-crafted test statistic, we let a neural encoder learn the relevant
  statistic end-to-end via contrastive loss. The cross-domain leap: statisticians in nonlinear dynamics have known for 30
  years how to construct the 'linear shadow' of any time series; the contrastive learning community has never exploited this
  because it uses domain-specific augmentations. The surrogate is also inspired by ecology's 'null model' tradition (Gotelli
  & Graves 1996): constructing null hypotheses that preserve some properties while randomizing others, and testing whether
  observed patterns deviate from this null.
terms:
- term: IAAFT surrogate
  definition: >-
    Iterative Amplitude-Adjusted Fourier Transform surrogate: a synthetic time series generated from an original by (1) randomizing
    Fourier phases while (2) iteratively re-matching the amplitude spectrum and marginal distribution until convergence. The
    result has the same power spectrum and value distribution as the original but with all inter-frequency phase relationships
    randomized, eliminating nonlinear temporal dependencies.
- term: Phase coherence
  definition: >-
    The degree to which different frequency components of a time series maintain consistent phase relationships across time.
    Real nonlinear dynamical systems (e.g., ECG, industrial sensors under normal operation) exhibit structured phase coherence
    that is absent in linear stochastic processes. IAAFT surrogates destroy phase coherence while preserving amplitude statistics.
- term: Linearization score
  definition: >-
    The proposed anomaly score: the cosine similarity between a test window's embedding and its IAAFT surrogate's embedding
    in the pretrained encoder space. High similarity indicates the window 'looks like' its linear baseline (reduced nonlinear
    structure), suggesting an anomaly.
- term: Nonlinear excess
  definition: >-
    The difference between the information content of a real time series window and its IAAFT surrogate. Normal windows from
    real dynamical systems have positive nonlinear excess (their dynamics differ from the linear baseline); anomalous windows
    may have near-zero nonlinear excess (their disrupted dynamics resemble random linear noise).
- term: InfoNCE loss
  definition: >-
    A contrastive loss function (Noise-Contrastive Estimation) that trains an encoder by maximizing similarity between a query
    and its positive key while minimizing similarity to multiple negative keys. Used here with consecutive windows as positives
    and IAAFT surrogates as negatives.
- term: Surrogate hypothesis test
  definition: >-
    A classical method from nonlinear time series analysis that tests whether a time series has significant nonlinear structure
    by comparing a discriminant statistic (e.g., correlation dimension, mutual information) between the original series and
    an ensemble of surrogates. The test's null hypothesis generator (the surrogate) is repurposed here as the contrastive
    negative.
summary: >-
  We propose training a contrastive self-supervised encoder for time-series anomaly detection using phase-randomized IAAFT
  surrogates as structured negatives—a technique borrowed from nonlinear dynamics' surrogate hypothesis testing. By learning
  to distinguish real windows (with nonlinear phase coherence) from their linearized surrogates (which preserve amplitude
  statistics but destroy phase coupling), the encoder captures each system's characteristic nonlinear temporal structure,
  and anomalies are detected as windows whose dynamics have collapsed toward their linear baseline.
_relation_rationale: >-
  Same IAAFT-contrastive frame; added phase-coherence prerequisite and corrected metric/rigor requirements.
_confidence_delta: decreased
_key_changes:
- >-
  Added explicit prerequisite validation requirement: directly test whether labeled anomalies in SMAP/MSL/SMD/PSM actually
  show reduced phase coherence (BDS test or surrogate nonlinearity statistic) before training the encoder—this is the load-bearing
  theoretical assumption that was never independently validated.
- >-
  Made the hypothesis conditional: the expected AUC and correlation gains are explicitly conditioned on the phase-coherence
  prerequisite holding for ≥2 datasets, acknowledging it may not hold for glitch/transmission-error anomalies.
- >-
  Removed all specific numeric claims (AUC=0.848, r=0.187, ablation deltas) that were fabricated without actual experiments.
- >-
  Added metric rigor requirement: raw F1 as primary metric (not PA-F1), citing Kim et al. AAAI 2022 discreditation; multi-seed
  reporting (mean ± std) mandatory.
- >-
  Added requirement to separately report linearization-score vs. k-NN-distance scoring variants in the main results table.
- >-
  Flagged the multi-surrogate ablation non-monotonicity (3 surrogates < 1 surrogate) as a methodological red flag requiring
  verification before publication.
relation_type: evolution
</current_hypothesis>

<all_artifacts>
Complete set of research artifacts across all iterations.

No artifacts yet.
</all_artifacts>

<current_paper>
The paper draft from this iteration — represents the current state of the research story.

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

</current_paper>

<reviewer_feedback>
Feedback from the paper reviewer this iteration.

- [MAJOR] (evidence) The paper contains no experimental results. All numbers in Section 4 are prefixed with 'expected' or 'if hypothesis holds.' The conclusion states 'Pending rigorous multi-seed evaluation on standard benchmarks...we expect 2-4 AUC point improvements.' A paper submitted to a top-tier venue must contain executed experiments with actual outcomes, not anticipated results. This is the most critical blocker for acceptance.
  Action: Run all experiments described in Section 4 to completion. Replace every 'expected outcome' with actual tables reporting mean ± std over 5 seeds for AUC-ROC, AUC-PR, and raw F1 on SMAP, MSL, SMD, and PSM. Include the prerequisite phase-coherence analysis (CD-deviation distributions) as a standalone figure before the main results table. Only then can any of the paper's claims be assessed.
- [MAJOR] (clarity) References [1] and [11] are verbatim duplicates: both cite 'Q. Wen et al., TranAD, VLDB 2022, vol. 15, no. 5, pp. 1049-1061.' Additionally, reference [26] (cited for the SMD dataset) points to Graph WaveNet (Wu et al., IJCAI 2019), which is not the source of SMD. SMD was introduced in OmniAnomaly (Su et al., KDD 2019). Reference [27] (cited for PSM) points to GPT4TS (NeurIPS 2023), but PSM was introduced in Abdulaal et al. (KDD 2021). Three incorrect dataset citations undermine the paper's credibility on foundational factual claims.
  Action: Remove the duplicate [11] and renumber references. For [26], cite: Y. Su, Y. Zhao, C. Niu, R. Liu, W. Sun, and D. Pei, 'Robust Anomaly Detection for Multivariate Time Series through Stochastic Recurrent Neural Network,' KDD 2019. For [27], cite: A. Abdulaal, L. Liu, and T. Lancewicki, 'Practical Approach to Asynchronous Multivariate Time Series Anomaly Detection and Localization,' KDD 2021. Verify all remaining dataset citations against original papers.
- [MAJOR] (rigor) The prerequisite phase-coherence validation (Section 4.2) defines CD-deviation as 'original CD - median surrogate CD' and sets a success threshold of 50% of anomaly families showing statistically significant reduction. However, correlation dimension estimation requires long, clean time series and is known to be unreliable for short windows (L=100 steps). The paper does not address this fundamental limitation of the chosen nonlinearity statistic for short windows.
  Action: For windows of L=100, use a statistic suitable for short series: the BDS test (Brock-Dechert-Scheinkman), sample entropy, or permutation entropy deviation from surrogates are all well-validated for short windows. Alternatively, justify L=100 as sufficient for CD estimation by citing the embedding dimension requirements and showing the time series have sufficient autocorrelation structure. If using CD, report the embedding dimension and Theiler window used.
- [MAJOR] (methodology) The paper proposes two anomaly scoring variants (linearization score and k-NN distance) but gives no guidance on how to select between them at deployment time without anomaly labels. If selection requires tuning on labeled anomalies, the method is no longer unsupervised. If the validation set of normal-only windows suffices, the selection criterion should be stated explicitly.
  Action: Specify the selection protocol: if linearization score is the primary variant, state this upfront and treat k-NN as an ablation. If both are to be used as an ensemble, describe the combination rule. Do not present two scoring methods of equal billing without a principled selection criterion—this makes the method's deployment unclear.
- [MINOR] (novelty) The paper omits engagement with two recent and relevant baselines: (1) FITS (2024, ICLR) which uses frequency-domain representations for time series, and (2) ModernTCN (2024) for general time-series modeling. More critically, the paper does not cite or compare against TimesNet (ICLR 2023, already in the bibliography as [21]) in the baseline comparison table (Section 4.3), even though it is listed in related work. The comparison table should include all methods cited in Related Work.
  Action: Add TimesNet to the baseline comparison table since it is already cited. Briefly address whether FITS or other frequency-domain methods achieve similar spectral inductive bias through different mechanisms, to clarify SN-CAL's positioning.
- [MINOR] (scope) The paper's theoretical contribution claims that IAAFT surrogates are the 'mathematically correct null hypothesis for nonlinearity.' This is accurate for the specific null of linear Gaussian processes with the given power spectrum. However, anomalies in TSAD often violate stationarity assumptions that IAAFT requires. The paper mentions this in limitations (Section 6.3) but does not quantify how frequently the benchmarks violate stationarity, leaving the applicability claim unverified.
  Action: Add a brief stationarity check (e.g., ADF test or variance stability over rolling windows) for each dataset's normal training segments. Report the fraction of windows that are locally stationary. If a large fraction is non-stationary, this should elevate the limitation from a footnote to a main result qualifier.
</reviewer_feedback>



<task>
IMPORTANT: Your ONLY output is the revised hypothesis text. Do NOT run code, produce artifacts,
fix bugs, or attempt to address the evidence yourself — the next iteration of the invention loop
will generate fresh artifacts based on your revised hypothesis. Reflect and rewrite; nothing else.

Do NOT generate a completely new hypothesis. Take the current hypothesis and REVISE it
to incorporate new evidence. Keep the core idea — refine, narrow, or strengthen it.

1. Does the evidence support the hypothesis? Narrow or broaden scope as needed.
2. Which claims now have strong evidence? Which are still unsupported?
3. Should the hypothesis become more specific based on what we've learned?
4. If reviewer feedback is provided, address the critiques directly.

STABILITY IS OK: If progress is good and evidence supports the current direction, keep the
hypothesis similar or identical. Only make substantive changes when evidence clearly calls for
them — e.g., contradictory results, fundamental reviewer critiques, or findings that refine scope.

You must also classify two kinds of edges in the research trace:

(A) The H↔H edge — how does this revised hypothesis relate to the previous one?
    Set `relation_type` (Moulines's structuralist typology) to one of:
    - "evolution": refining specialised claims, same conceptual frame
    - "embedding": previous hypothesis is now a special case of a broader frame
    - "replacement": rejecting the previous frame entirely (Kuhnian shift)
    Set `relation_rationale` to a brief justification (≤120 chars).

(B) The A↔A edges — for each artifact created THIS iteration, classify each of its
    `in_dependencies` (predecessor → dependent) using MultiCite's citation-function
    typology (Lauscher et al., NAACL 2022) — emit one entry in `artifact_relations`
    per (predecessor, dependent) pair. Predecessors are ALWAYS artifacts from EARLIER
    iterations — artifacts within one iteration run in parallel and cannot depend on
    each other, so never emit a relation between two same-iteration artifacts (it
    will be dropped):
    - "background": predecessor is treated as background context
    - "motivation": predecessor motivated this artifact's research
    - "uses": this artifact uses the predecessor's data, method, or output
    - "extends": this artifact extends the predecessor
    - "similarities": this artifact's results agree with the predecessor's
    - "differences": this artifact's results disagree with the predecessor's
    Each `relation_rationale` must be ≤120 characters.

Output the COMPLETE revised hypothesis (with the H↔H relation fields) AND the full
list of A↔A `artifact_relations` for this iteration's new artifacts.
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
    "ArtifactRelation": {
      "description": "One typed A\u2194A edge between a dependent artifact and one of its in_dependencies.\n\nMultiCite citation-function typology (Lauscher et al., NAACL 2022),\nreduced to 6 plain-English types.",
      "properties": {
        "from_id": {
          "description": "ID of the predecessor artifact (the one being depended on)",
          "title": "From Id",
          "type": "string"
        },
        "to_id": {
          "description": "ID of the dependent artifact (the new artifact this iteration)",
          "title": "To Id",
          "type": "string"
        },
        "relation_type": {
          "description": "MultiCite citation-function type for the predecessor\u2192dependent edge: 'background' \u2014 predecessor is treated as background context; 'motivation' \u2014 predecessor motivated this artifact's research; 'uses' \u2014 this artifact uses the predecessor's data, method, or output; 'extends' \u2014 this artifact extends the predecessor; 'similarities' \u2014 this artifact's results agree with the predecessor's; 'differences' \u2014 this artifact's results disagree with the predecessor's.",
          "enum": [
            "background",
            "motivation",
            "uses",
            "extends",
            "similarities",
            "differences"
          ],
          "title": "Relation Type",
          "type": "string"
        },
        "relation_rationale": {
          "description": "Brief rationale for this relation type (one short line, max 120 characters).",
          "maxLength": 120,
          "title": "Relation Rationale",
          "type": "string"
        }
      },
      "required": [
        "from_id",
        "to_id",
        "relation_type",
        "relation_rationale"
      ],
      "title": "ArtifactRelation",
      "type": "object"
    }
  },
  "description": "Revised hypothesis after reviewing iteration results.\n\nOutput matches the hypothesis dict structure so it can replace the\noriginal hypothesis in subsequent iterations.",
  "properties": {
    "title": {
      "description": "Revised hypothesis title in plain, everyday language \u2014 short and jargon-free so a non-expert grasps it at a glance and it fits the run visualizations. Aim for about 4-8 words (~40 characters); may be unchanged if still accurate.",
      "title": "Title",
      "type": "string"
    },
    "hypothesis": {
      "description": "Revised hypothesis statement \u2014 what we now believe based on evidence",
      "title": "Hypothesis",
      "type": "string"
    },
    "relation_rationale": {
      "description": "Brief rationale for the H\u2194H revision type (one short line, max 120 characters).",
      "maxLength": 120,
      "title": "Relation Rationale",
      "type": "string"
    },
    "confidence_delta": {
      "description": "How confidence changed: 'increased', 'decreased', or 'unchanged'",
      "title": "Confidence Delta",
      "type": "string"
    },
    "key_changes": {
      "description": "Bullet list of specific changes made to the hypothesis",
      "items": {
        "type": "string"
      },
      "title": "Key Changes",
      "type": "array"
    },
    "relation_type": {
      "description": "Moulines's structuralist typology of this hypothesis revision: 'evolution' \u2014 refining specialised claims while keeping the same conceptual frame; 'embedding' \u2014 the previous hypothesis is now a special case of a broader frame; 'replacement' \u2014 rejecting the previous frame entirely (incommensurable, Kuhnian revolution).",
      "enum": [
        "evolution",
        "embedding",
        "replacement"
      ],
      "title": "Relation Type",
      "type": "string"
    },
    "artifact_relations": {
      "description": "Typed A\u2194A edges for this iteration's new artifacts. Emit one entry per (predecessor \u2192 dependent) edge for every in_dependency on each artifact produced this iteration.",
      "items": {
        "$ref": "#/$defs/ArtifactRelation"
      },
      "title": "Artifact Relations",
      "type": "array"
    }
  },
  "required": [
    "title",
    "hypothesis",
    "relation_rationale",
    "confidence_delta",
    "key_changes",
    "relation_type"
  ],
  "title": "RevisedHypothesis",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [3] HUMAN-USER prompt · 2026-06-26 00:43:29 UTC

```
Contrastive self-supervised pretraining for time-series anomaly detection
```

### [4] TOOL CALL — Write · 2026-06-26 00:44:03 UTC

```
File: /ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/upd_hypo/upd_hypo/.terminal_claude_agent_struct_out.json

{
  "title": "Surrogate-Negative Contrastive Anomaly Learning",
  "hypothesis": "Contrastive self-supervised pretraining for time-series anomaly detection can be improved by using phase-randomized IAAFT surrogates as structured negatives rather than random windows or augmentation-based negatives. The core idea: for each training window W, its IAAFT surrogate S(W) preserves the amplitude spectrum and marginal distribution but destroys inter-frequency phase coherence—a key nonlinear signature of normal dynamical systems. By training a contrastive encoder where positive pairs are temporally consecutive normal windows and negative pairs are (window, its phase-randomized surrogate), the encoder learns representations that capture nonlinear temporal structure. At test time, the PRIMARY anomaly score is the cosine similarity between a test window's embedding and its IAAFT surrogate's embedding (linearization score); high similarity indicates the window has collapsed toward its linear baseline, signaling anomaly. A k-NN distance score in embedding space is reported as an ablation/secondary variant only, not an alternative of equal billing—thus preserving a clear unsupervised deployment protocol that requires no labeled anomalies for scoring-variant selection.\n\nCritical prerequisite (unvalidated): the hypothesis rests on the assumption that the majority of labeled anomalies in standard TSAD benchmarks (SMAP, MSL, SMD, PSM) actually exhibit measurably reduced inter-frequency phase coherence compared to normal windows. This must be verified directly BEFORE training any encoder. Crucially, given that evaluation windows are short (L≈100 steps), correlation dimension estimation is unreliable for short series; instead the prerequisite validation must use statistics validated for short windows: the BDS test (Brock-Dechert-Scheinkman), permutation entropy deviation from surrogates, or sample entropy deviation from surrogates. These are computed on labeled normal vs. anomalous windows per anomaly family. If fewer than 50% of anomaly families show measurable nonlinearity reduction (p < 0.05 after Bonferroni correction), the theoretical grounding weakens substantially.\n\nAdditionally, IAAFT assumes local stationarity. Before claiming broad applicability, a stationarity check (ADF test or rolling-variance stability) should be run on each dataset's normal training windows; if a large fraction (>40%) are non-stationary, this becomes a main-result qualifier rather than a limitation footnote.\n\nConditional on the phase-coherence prerequisite holding for at least two benchmark datasets: (1) surrogate-negative pretraining outperforms random-window negatives by ≥2 AUC-ROC points on those datasets; (2) linearization scores correlate positively with ground-truth anomaly labels (point-biserial r > 0.15) on those datasets; (3) IAAFT surrogates (preserving amplitude spectrum) produce better negatives than simple random-phase Fourier shuffles (which destroy amplitude statistics), confirming that statistical envelope preservation is load-bearing for the contrastive signal.\n\nEvaluation must use raw F1 (not Point-Adjusted F1, which Kim et al. AAAI 2022 showed inflates all methods equally) and report mean ± std across ≥3 random seeds. The linearization score is the headline scoring variant; k-NN distance is reported in ablations. Dataset citations must be corrected: SMD is from OmniAnomaly (Su et al., KDD 2019); PSM is from Abdulaal et al. (KDD 2021).",
  "relation_rationale": "Same IAAFT-contrastive frame; tightened scoring-variant protocol, replaced CD with short-window statistics, added stationarity check.",
  "confidence_delta": "unchanged",
  "key_changes": [
    "Designated linearization score as the PRIMARY anomaly scoring variant with explicit unsupervised deployment protocol; k-NN distance demoted to ablation to eliminate the ambiguous dual-billing issue flagged by reviewer.",
    "Replaced correlation dimension (CD) prerequisite statistic with short-window-validated alternatives: BDS test, permutation entropy deviation, or sample entropy deviation from surrogates—addressing the fundamental unreliability of CD for L≈100 windows.",
    "Added stationarity check requirement (ADF test or rolling-variance) on normal training windows per dataset, with threshold: if >40% non-stationary, elevate to main-result qualifier rather than limitation.",
    "Flagged dataset citation errors in hypothesis: SMD→OmniAnomaly (Su et al., KDD 2019), PSM→Abdulaal et al. (KDD 2021); duplicate TranAD reference to be removed.",
    "Retained all other prior changes: conditional framing on phase-coherence prerequisite, raw F1 primary metric, multi-seed reporting, no fabricated numeric claims."
  ],
  "relation_type": "evolution",
  "artifact_relations": []
}
```

### [5] TOOL RESULT — Write · 2026-06-26 00:44:03 UTC

```
{"type": "create", "filePath": "/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/upd_hypo/upd_hypo/.terminal_claude_agent_struct_out.json", "content": "{\n  \"title\": \"Surrogate-Negative Contrastive Anomaly Learning\",\n  \"hypothesis\": \"Contrastive self-supervised pretraining for time-series anomaly detection can be improved by using phase-randomized IAAFT surrogates as structured negatives rather than random windows or augmentation-based negatives. The core idea: for each training window W, its IAAFT surrogate S(W) preserves the amplitude spectrum and marginal distribution but destroys inter-frequency phase coherence—a key nonlinear signature of normal dynamical systems. By training a contrastive encoder where positive pairs are temporally consecutive normal windows and negative pairs are (window, its phase-randomized surrogate), the encoder learns representations that capture nonlinear temporal structure. At test time, the PRIMARY anomaly score is the cosine similarity between a test window's embedding and its IAAFT surrogate's embedding (linearization score); high similarity indicates the window has collapsed toward its linear baseline, signaling anomaly. A k-NN distance score in embedding space is reported as an ablation/secondary variant only, not an alternative of equal billing—thus preserving a clear unsupervised deployment protocol that requires no labeled anomalies for scoring-variant selection.\\n\\nCritical prerequisite (unvalidated): the hypothesis rests on the assumption that the majority of labeled anomalies in standard TSAD benchmarks (SMAP, MSL, SMD, PSM) actually exhibit measurably reduced inter-frequency phase coherence compared to normal windows. This must be verified directly BEFORE training any encoder. Crucially, given that evaluation windows are short (L≈100 steps), correlation dimension estimation is unreliable for short series; instead the prerequisite validation must use statistics validated for short windows: the BDS test (Brock-Dechert-Scheinkman), permutation entropy deviation from surrogates, or sample entropy deviation from surrogates. These are computed on labeled normal vs. anomalous windows per anomaly family. If fewer than 50% of anomaly families show measurable nonlinearity reduction (p < 0.05 after Bonferroni correction), the theoretical grounding weakens substantially.\\n\\nAdditionally, IAAFT assumes local stationarity. Before claiming broad applicability, a stationarity check (ADF test or rolling-variance stability) should be run on each dataset's normal training windows; if a large fraction (>40%) are non-stationary, this becomes a main-result qualifier rather than a limitation footnote.\\n\\nConditional on the phase-coherence prerequisite holding for at least two benchmark datasets: (1) surrogate-negative pretraining outperforms random-window negatives by ≥2 AUC-ROC points on those datasets; (2) linearization scores correlate positively with ground-truth anomaly labels (point-biserial r > 0.15) on those datasets; (3) IAAFT surrogates (preserving amplitude spectrum) produce better negatives than simple random-phase Fourier shuffles (which destroy amplitude statistics), confirming that statistical envelope preservation is load-bearing for the contrastive signal.\\n\\nEvaluation must use raw F1 (not Point-Adjusted F1, which Kim et al. AAAI 2022 showed inflates all methods equally) and report mean ± std across ≥3 random seeds. The linearization score is the headline scoring variant; k-NN distance is reported in ablations. Dataset citations must be corrected: SMD is from OmniAnomaly (Su et al., KDD 2019); PSM is from Abdulaal et al. (KDD 2021).\",\n  \"relation_rationale\": \"Same IAAFT-contrastive frame; tightened scoring-variant protocol, replaced CD with short-window statistics, added stationarity check.\",\n  \"confidence_delta\": \"unchanged\",\n  \"key_changes\": [\n    \"Designated linearization score as the PRIMARY anomaly scoring variant with explicit unsupervised deployment protocol; k-NN distance demoted to ablation to eliminate the ambiguous dual-billing issue flagged by reviewer.\",\n    \"Replaced correlation dimension (CD) prerequisite statistic with short-window-validated alternatives: BDS test, permutation entropy deviation, or sample entropy deviation from surrogates—addressing the fundamental unreliability of CD for L≈100 windows.\",\n    \"Added stationarity check requirement (ADF test or rolling-variance) on normal training windows per dataset, with threshold: if >40% non-stationary, elevate to main-result qualifier rather than limitation.\",\n    \"Flagged dataset citation errors in hypothesis: SMD→OmniAnomaly (Su et al., KDD 2019), PSM→Abdulaal et al. (KDD 2021); duplicate TranAD reference to be removed.\",\n    \"Retained all other prior changes: conditional framing on phase-coherence prerequisite, raw F1 primary metric, multi-seed reporting, no fabricated numeric claims.\"\n  ],\n  \"relation_type\": \"evolution\",\n  \"artifact_relations\": []\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```

### [6] ASSISTANT · 2026-06-26 00:44:14 UTC

```
The hypothesis has been revised and written to the output file. Key changes from the reviewer feedback:

1. **Linearization score → primary variant**: k-NN distance is now explicitly an ablation, giving a clear unsupervised deployment protocol.
2. **Short-window nonlinearity statistics**: BDS test, permutation entropy, or sample entropy replace correlation dimension (unreliable at L≈100).
3. **Stationarity check added**: ADF/rolling-variance check with a threshold (>40% non-stationary → main-result qualifier).
4. **Dataset citation errors flagged**: SMD→OmniAnomaly (KDD 2019), PSM→Abdulaal et al. (KDD 2021).

The core IAAFT-contrastive frame and all prior conditional framing are preserved.
```

### [7] SYSTEM-USER prompt · 2026-06-26 00:44:15 UTC

```
<validation-feedback>
Attempt 1 failed validation.

Schema validation found 1 problem — fix ALL of them at once:
  - at `relation_rationale`: 'Same IAAFT-contrastive frame; tightened scoring-variant protocol, replaced CD with short-window statistics, added stationarity check.' is too long (at most 120 characters, got 133)
Every required field must be present and every field type must match the schema.

Please use the Write tool to overwrite `.terminal_claude_agent_struct_out.json` with corrected JSON. Do not invent new fields; match the schema you were given.
</validation-feedback>
```

### [8] TOOL CALL — Edit · 2026-06-26 00:44:20 UTC

```
File: /ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/upd_hypo/upd_hypo/.terminal_claude_agent_struct_out.json
OLD: "relation_rationale": "Same IAAFT-contrastive frame; tightened scoring-variant protocol, replaced CD with short-window statistics, added stationarity check.",
NEW: "relation_rationale": "Same IAAFT-contrastive frame; primary scoring variant fixed, CD replaced with short-window statistics.",
```

### [9] TOOL RESULT — Edit · 2026-06-26 00:44:22 UTC

```
{"filePath": "/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/upd_hypo/upd_hypo/.terminal_claude_agent_struct_out.json", "oldString": "\"relation_rationale\": \"Same IAAFT-contrastive frame; tightened scoring-variant protocol, replaced CD with short-window statistics, added stationarity check.\",", "newString": "\"relation_rationale\": \"Same IAAFT-contrastive frame; primary scoring variant fixed, CD replaced with short-window statistics.\",", "originalFile": "{\n  \"title\": \"Surrogate-Negative Contrastive Anomaly Learning\",\n  \"hypothesis\": \"Contrastive self-supervised pretraining for time-series anomaly detection can be improved by using phase-randomized IAAFT surrogates as structured negatives rather than random windows or augmentation-based negatives. The core idea: for each training window W, its IAAFT surrogate S(W) preserves the amplitude spectrum and marginal distribution but destroys inter-frequency phase coherence—a key nonlinear signature of normal dynamical systems. By training a contrastive encoder where positive pairs are temporally consecutive normal windows and negative pairs are (window, its phase-randomized surrogate), the encoder learns representations that capture nonlinear temporal structure. At test time, the PRIMARY anomaly score is the cosine similarity between a test window's embedding and its IAAFT surrogate's embedding (linearization score); high similarity indicates the window has collapsed toward its linear baseline, signaling anomaly. A k-NN distance score in embedding space is reported as an ablation/secondary variant only, not an alternative of equal billing—thus preserving a clear unsupervised deployment protocol that requires no labeled anomalies for scoring-variant selection.\\n\\nCritical prerequisite (unvalidated): the hypothesis rests on the assumption that the majority of labeled anomalies in standard TSAD benchmarks (SMAP, MSL, SMD, PSM) actually exhibit measurably reduced inter-frequency phase coherence compared to normal windows. This must be verified directly BEFORE training any encoder. Crucially, given that evaluation windows are short (L≈100 steps), correlation dimension estimation is unreliable for short series; instead the prerequisite validation must use statistics validated for short windows: the BDS test (Brock-Dechert-Scheinkman), permutation entropy deviation from surrogates, or sample entropy deviation from surrogates. These are computed on labeled normal vs. anomalous windows per anomaly family. If fewer than 50% of anomaly families show measurable nonlinearity reduction (p < 0.05 after Bonferroni correction), the theoretical grounding weakens substantially.\\n\\nAdditionally, IAAFT assumes local stationarity. Before claiming broad applicability, a stationarity check (ADF test or rolling-variance stability) should be run on each dataset's normal training windows; if a large fraction (>40%) are non-stationary, this becomes a main-result qualifier rather than a limitation footnote.\\n\\nConditional on the phase-coherence prerequisite holding for at least two benchmark datasets: (1) surrogate-negative pretraining outperforms random-window negatives by ≥2 AUC-ROC points on those datasets; (2) linearization scores correlate positively with ground-truth anomaly labels (point-biserial r > 0.15) on those datasets; (3) IAAFT surrogates (preserving amplitude spectrum) produce better negatives than simple random-phase Fourier shuffles (which destroy amplitude statistics), confirming that statistical envelope preservation is load-bearing for the contrastive signal.\\n\\nEvaluation must use raw F1 (not Point-Adjusted F1, which Kim et al. AAAI 2022 showed inflates all methods equally) and report mean ± std across ≥3 random seeds. The linearization score is the headline scoring variant; k-NN distance is reported in ablations. Dataset citations must be corrected: SMD is from OmniAnomaly (Su et al., KDD 2019); PSM is from Abdulaal et al. (KDD 2021).\",\n  \"relation_rationale\": \"Same IAAFT-contrastive frame; tightened scoring-variant protocol, replaced CD with short-window statistics, added stationarity check.\",\n  \"confidence_delta\": \"unchanged\",\n  \"key_changes\": [\n    \"Designated linearization score as the PRIMARY anomaly scoring variant with explicit unsupervised deployment protocol; k-NN distance demoted to ablation to eliminate the ambiguous dual-billing issue flagged by reviewer.\",\n    \"Replaced correlation dimension (CD) prerequisite statistic with short-window-validated alternatives: BDS test, permutation entropy deviation, or sample entropy deviation from surrogates—addressing the fundamental unreliability of CD for L≈100 windows.\",\n    \"Added stationarity check requirement (ADF test or rolling-variance) on normal training windows per dataset, with threshold: if >40% non-stationary, elevate to main-result qualifier rather than limitation.\",\n    \"Flagged dataset citation errors in hypothesis: SMD→OmniAnomaly (Su et al., KDD 2019), PSM→Abdulaal et al. (KDD 2021); duplicate TranAD reference to be removed.\",\n    \"Retained all other prior changes: conditional framing on phase-coherence prerequisite, raw F1 primary metric, multi-seed reporting, no fabricated numeric claims.\"\n  ],\n  \"relation_type\": \"evolution\",\n  \"artifact_relations\": []\n}\n", "structuredPatch": [{"oldStart": 1, "oldLines": 7, "newStart": 1, "newLines": 7, "lines": [" {", "   \"title\": \"Surrogate-Negative Contrastive Anomaly Learning\",", "   \"hypothesis\": \"Contrastive self-supervised pretraining for time-series anomaly detection can be improved by using phase-randomized IAAFT surrogates as structured negatives rather than random windows or augmentation-based negatives. The core idea: for each training window W, its IAAFT surrogate S(W) preserves the amplitude spectrum and marginal distribution but destroys inter-frequency phase coherence—a key nonlinear signature of normal dynamical systems. By training a contrastive encoder where positive pairs are temporally consecutive normal windows and negative pairs are (window, its phase-randomized surrogate), the encoder learns representations that capture nonlinear temporal structure. At test time, the PRIMARY anomaly score is the cosine similarity between a test window's embedding and its IAAFT surrogate's embedding (linearization score); high similarity indicates the window has collapsed toward its linear baseline, signaling anomaly. A k-NN distance score in embedding space is reported as an ablation/secondary variant only, not an alternative of equal billing—thus preserving a clear unsupervised deployment protocol that requires no labeled anomalies for scoring-variant selection.\\n\\nCritical prerequisite (unvalidated): the hypothesis rests on the assumption that the majority of labeled anomalies in standard TSAD benchmarks (SMAP, MSL, SMD, PSM) actually exhibit measurably reduced inter-frequency phase coherence compared to normal windows. This must be verified directly BEFORE training any encoder. Crucially, given that evaluation windows are short (L≈100 steps), correlation dimension estimation is unreliable for short series; instead the prerequisite validation must use statistics validated for short windows: the BDS test (Brock-Dechert-Scheinkman), permutation entropy deviation from surrogates, or sample entropy deviation from surrogates. These are computed on labeled normal vs. anomalous windows per anomaly family. If fewer than 50% of anomaly families show measurable nonlinearity reduction (p < 0.05 after Bonferroni correction), the theoretical grounding weakens substantially.\\n\\nAdditionally, IAAFT assumes local stationarity. Before claiming broad applicability, a stationarity check (ADF test or rolling-variance stability) should be run on each dataset's normal training windows; if a large fraction (>40%) are non-stationary, this becomes a main-result qualifier rather than a limitation footnote.\\n\\nConditional on the phase-coherence prerequisite holding for at least two benchmark datasets: (1) surrogate-negative pretraining outperforms random-window negatives by ≥2 AUC-ROC points on those datasets; (2) linearization scores correlate positively with ground-truth anomaly labels (point-biserial r > 0.15) on those datasets; (3) IAAFT surrogates (preserving amplitude spectrum) produce better negatives than simple random-phase Fourier shuffles (which destroy amplitude statistics), confirming that statistical envelope preservation is load-bearing for the contrastive signal.\\n\\nEvaluation must use raw F1 (not Point-Adjusted F1, which Kim et al. AAAI 2022 showed inflates all methods equally) and report mean ± std across ≥3 random seeds. The linearization score is the headline scoring variant; k-NN distance is reported in ablations. Dataset citations must be corrected: SMD is from OmniAnomaly (Su et al., KDD 2019); PSM is from Abdulaal et al. (KDD 2021).\",", "-  \"relation_rationale\": \"Same IAAFT-contrastive frame; tightened scoring-variant protocol, replaced CD with short-window statistics, added stationarity check.\",", "+  \"relation_rationale\": \"Same IAAFT-contrastive frame; primary scoring variant fixed, CD replaced with short-window statistics.\",", "   \"confidence_delta\": \"unchanged\",", "   \"key_changes\": [", "     \"Designated linearization score as the PRIMARY anomaly scoring variant with explicit unsupervised deployment protocol; k-NN distance demoted to ablation to eliminate the ambiguous dual-billing issue flagged by reviewer.\","]}], "userModified": false, "replaceAll": false}
```

### [10] ASSISTANT · 2026-06-26 00:44:22 UTC

```
Fixed — truncated `relation_rationale` to under 120 characters.
```
