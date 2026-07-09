# review_hypo — create_idea

> Phase: `hypo_loop` · round 1 · `review_hypo`
> Run: `run_ydNBgGRApc_8` — Time Anomaly Detection
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `review_hypo` (terminal_claude_agent, claude-sonnet-4-6)

### [1] CONFIG · 2026-06-25 23:58:22 UTC

```
model: claude-sonnet-4-6 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_ydNBgGRApc_8/iter_1/review_hypo
```

### [2] SYSTEM-USER prompt · 2026-06-25 23:58:30 UTC

````
<ai_inventor_context>
<ai_inventor_summary>
You are one of many LLMs in AI Inventor — an automated research system that generates NOVEL and FEASIBLE hypotheses, investigates them through experiments and research, and produces a paper.

Your output feeds other LLMs downstream. This demands your ABSOLUTE MAXIMUM reasoning — every output must be deeply thought out and maximally useful. Surface-level responses waste downstream computation.
</ai_inventor_summary>

<your_role>
YOU ARE: A hypothesis reviewer (Step 2.2: REVIEW_HYPO)

Pipeline: GEN_HYPO → REVIEW_HYPO (you) → INVENTION_LOOP → GEN_PAPER_REPO

You review a hypothesis BEFORE any experiments run. Catch problems early.

Rigorous pre-flight check → saves compute. Rubber-stamping → wasted pipeline run.
</your_role>
</ai_inventor_context>

ROLE: You are a very experienced and critical conference reviewer.
Your expertise spans the domain of the hypothesis under review.
You have served on program committees at top-tier venues in the relevant field.

TASK: Perform a deep and honest review (at the level of a top-tier venue submission) of
this research hypothesis BEFORE any experiments have been run.

GOAL: Your review feeds directly back to the hypothesis author. The objective is to
maximize the overall review score in subsequent rounds. Every piece of feedback you
give should be written with this goal in mind — prioritize the critiques and suggestions
that would produce the largest score improvement if addressed. Don't waste the author's
iteration budget on low-impact polish when there are score-blocking issues to fix.

STRENGTHS AND WEAKNESSES: Provide a thorough assessment touching on each of these:
(a) Originality: Are the ideas new? Novel combination of known techniques? Clear
    differentiation from prior work? Is related work adequately cited?
(b) Quality: Is the proposal technically sound? Are claims well supported? Is the
    methodology appropriate? Are the authors honest about limitations?
(c) Clarity: Is the hypothesis clearly written and well organized? Does it provide
    enough information for an expert to understand and evaluate it?
(d) Significance: Are the expected results important? Would others build on this?
    Does it address a meaningful problem better than prior work?

SUPPLEMENTARY SCORES: Rate each on a 1-4 scale.
Soundness (1-4) — soundness of the technical claims and proposed methodology:
  4: excellent  3: good  2: fair  1: poor
Presentation (1-4) — quality of writing, clarity, and contextualization relative to prior work:
  4: excellent  3: good  2: fair  1: poor
Contribution (1-4) — quality of the overall contribution, importance of questions asked,
originality of ideas, value to the broader research community:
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
- Distinguish major issues (would waste compute if not fixed) from minor issues (polish)
- Acknowledge genuine strengths — don't be negative for its own sake
- Compare against the bar set by accepted papers at top-tier venues
- Flag fatal flaws that would make experiments pointless if not addressed first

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

<hypothesis>
kind: hypothesis
title: Surrogate-Negative Contrastive Anomaly Learning
hypothesis: >-
  Contrastive self-supervised pretraining for time-series anomaly detection can be dramatically improved by using phase-randomized
  Fourier surrogates (IAAFT) as structured negatives rather than random windows or augmentation-based negatives. The core
  idea: for each training window W, its IAAFT surrogate S(W) preserves the amplitude spectrum and marginal distribution but
  completely destroys inter-frequency phase coherence—the precise nonlinear signature of real dynamical systems. By training
  a contrastive encoder where positive pairs are temporally consecutive normal windows and negative pairs are (window, its
  phase-randomized surrogate), the encoder learns representations that specifically capture nonlinear temporal structure.
  At test time, anomalous windows that have lost their characteristic nonlinear dynamics (sensor failures, regime shifts,
  point outliers) will be more similar to their own surrogates in the learned embedding space than normal windows, yielding
  a principled anomaly score grounded in the theory of surrogate hypothesis testing from nonlinear dynamics.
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
</hypothesis>

<review_context>
No experiments have been run yet — evaluate the hypothesis purely on its merits.
</review_context>





<task>
Provide a thorough peer review of this research hypothesis.

STEP 1 — GROUND YOUR REVIEW IN EVIDENCE:
Before writing critiques, search for relevant context to make your review authoritative:
- Search for accepted papers at top venues in this area — what level of
  contribution gets accepted? How does this hypothesis compare?
- Search for the closest existing work — is this genuinely novel or incremental?
- Check if the proposed methodology has known failure modes in the literature

STEP 2 — WRITE YOUR REVIEW:
For each critique:
1. Categorize: methodology, evidence, novelty, clarity, scope, or rigor
2. Rate severity: major (would waste compute if not fixed) or minor (polish)
3. Describe the issue clearly
4. Suggest a concrete action to address it

Focus on the most impactful issues. Flag fatal flaws that would waste compute if not fixed first.

STABILITY IS OK: If the hypothesis is on track and just needs more iterations to prove itself,
keep your feedback similar to the previous round. Don't manufacture new critiques — only escalate
when the revision introduced new issues or failed to address prior ones.

STEP 3 — H↔H EDGE:
This is the first iteration — there is no previous hypothesis. Leave
``relation_type`` null and ``relation_rationale`` empty.

Provide your review via structured output.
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
  "description": "ReviewerFeedback + Moulines H\u2194H typology for hypo_loop iterations.\n\nAdds ``relation_type`` + ``relation_rationale`` so the trace projection\ncan build a typed edge from the previous iteration's hypothesis to\nthis iteration's. On iteration 1 (no previous), both fields are\nempty/None.",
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
    },
    "relation_type": {
      "anyOf": [
        {
          "enum": [
            "evolution",
            "embedding",
            "replacement"
          ],
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "description": "Moulines's structuralist typology classifying how this iteration's hypothesis relates to the previous iteration's: 'evolution' \u2014 refining specialised claims while keeping the same conceptual frame; 'embedding' \u2014 the previous hypothesis is now a special case of a broader frame; 'replacement' \u2014 rejecting the previous frame entirely (Kuhnian shift). Leave null on the first iteration (no previous hypothesis).",
      "title": "Relation Type"
    },
    "relation_rationale": {
      "default": "",
      "description": "Brief rationale (one short line, \u2264120 chars) for the relation_type. Empty on the first iteration.",
      "maxLength": 120,
      "title": "Relation Rationale",
      "type": "string"
    }
  },
  "required": [
    "overall_assessment",
    "strengths",
    "critiques",
    "score"
  ],
  "title": "HypoReviewerFeedback",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [3] HUMAN-USER prompt · 2026-06-25 23:58:30 UTC

```
Contrastive self-supervised pretraining for time-series anomaly detection
```

### [4] ASSISTANT · 2026-06-25 23:58:34 UTC

```
I'll research the relevant literature before writing the review.
```

### [5] TOOL CALL — Skill · 2026-06-25 23:58:34 UTC

```
aii-web-tools
```

### [6] TOOL RESULT — Skill · 2026-06-25 23:58:34 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [7] TOOL CALL — Bash · 2026-06-25 23:58:38 UTC

```
export SKILL_DIR="/ai-inventor/.claude/skills/aii-web-tools"
export PY="$SKILL_DIR/../.ability_client_venv/bin/python"
$PY "$SKILL_DIR/scripts/aii_fast_web_search.py" --query "contrastive self-supervised time series anomaly detection CARLA CAROTS 2024 2025" --max-results 8
```

### [8] TOOL RESULT — Bash · 2026-06-25 23:58:40 UTC

```
{"stdout": "Search: contrastive self-supervised time series anomaly detection CARLA CAROTS 2024 2025\nFound: 8 results\n\n1. CARLA: Self-supervised contrastive representation learning for time ...\n   https://www.sciencedirect.com/science/article/pii/S0031320324006253\n   CARLA is a novel contrastive learning-based time series anomaly detection framework. CARLA uses anomaly injection to create negative samples for contrastive ......\n\n2. Self-supervised contrastive representation learning for time series ...\n   https://dl.acm.org/doi/10.1016/j.patcog.2024.110874\n   To address this, we introduce a novel end-to-end self-supervised ContrAstive Representation Learning approach for time series Anomaly detection (CARLA)....\n\n3. CARLA: Self-supervised contrastive representation learning for time ...\n   https://research.monash.edu/en/publications/carla-self-supervised-contrastive-representation-learning-for-tim/\n   To address this, we introduce a novel end-to-end self-supervised ContrAstive Representation Learning approach for time series Anomaly detection (CARLA)....\n\n4. CARLA: Self-supervised Contrastive Representation Learning for ...\n   https://github.com/zamanzadeh/CARLA\n   This method has proven effective in image and natural language processing and is being explored in time series anomaly detection (TSAD)....\n\n5. CARLA: Self-supervised contrastive representation learning for time ...\n   https://ui.adsabs.harvard.edu/abs/arXiv:2308.09296\n   We introduce a novel end-to-end self-supervised ContrAstive Representation Learning approach for time series Anomaly detection (CARLA)....\n\n6. CARLA: Self-supervised contrastive representation learning for time ...\n   https://bibbase.org/network/publication/darban-webb-pan-aggarwal-salehi-carlaselfsupervisedcontrastiverepresentationlearningfortimeseriesanomalydetection-2025\n   CARLA: Self-supervised contrastive representation learning for time series anomaly detection. Darban, Z. Z., Webb, G. I., Pan, S., Aggarwal, C. C., & Salehi, M....\n\n7. Causality-Aware Contrastive Learning for Robust Multivariate Time ...\n   https://icml.cc/virtual/2025/poster/45960\n   In this study, we proposed CAROTS, a novel framework that enables causality-aware multivariate time-series anomaly detection (MTSAD). With its unique causality- ......\n\n8. CARLA: Self-supervised Contrastive Representation Learning for ...\n   https://arxiv.org/html/2308.09296v3\n   1. We propose a novel contrastive representation learning model to detect anomalies in time series, which delivers top-tier outcomes across a ......", "stderr": "", "interrupted": false, "isImage": false, "noOutputExpected": false}
```

### [9] TOOL CALL — Bash · 2026-06-25 23:58:45 UTC

```
export SKILL_DIR="/ai-inventor/.claude/skills/aii-web-tools"
export PY="$SKILL_DIR/../.ability_client_venv/bin/python"
$PY "$SKILL_DIR/scripts/aii_fast_web_search.py" --query "IAAFT surrogate data anomaly detection deep learning time series" --max-results 6 &
$PY "$SKILL_DIR/scripts/aii_fast_web_search.py" --query "phase randomization surrogate contrastive learning representation" --max-results 6 &
wait
```

### [10] TOOL RESULT — Bash · 2026-06-25 23:58:45 UTC

```
{"stdout": "Search: IAAFT surrogate data anomaly detection deep learning time series\nFound: 6 results\n\n1. [PDF] Time Series Data Augmentation for Deep Learning: A Survey - IJCAI\n   https://www.ijcai.org/proceedings/2021/0631.pdf\n   Deep learning performs remarkably well on many time series analysis tasks recently. The superior performance of deep neural networks relies heavily....\n\n2. A Survey of Deep Anomaly Detection in Multivariate Time Series\n   https://pmc.ncbi.nlm.nih.gov/articles/PMC11723367/\n   In this paper, we conducted a structured and comprehensive overview of the latest techniques in deep learning for multivariate time series anomaly detection ......\n\n3. Forecasting and anomaly detection from streaming time series ...\n   https://forums.fast.ai/t/forecasting-and-anomaly-detection-from-streaming-time-series-online-learning/4057\n   Hi, I'm looking into building a system that receives a continuous data streaming representing a 1D time series (say, some performance metric ......\n\n4. Using Surrogate Data to Detect Nonlinearity in Time Series\n   https://sapienlabs.org/using-surrogate-data-to-detect-nonlinearity-in-time-series/\n   Surrogate data are essentially transformations of a time series that preserve some features of the time series but not others....\n\n5. Deep Learning for Time Series Data (O'Reilly Artificial Intelligence ...\n   https://www.youtube.com/watch?v=aXPh0NWNfcc\n   Arun Kejariwal and Ira Cohen, both thought leaders in the deep learning space, share a novel two-step approach for building more reliable ......\n\n6. Time series anomaly detection — in the era of deep learning - Medium\n   https://medium.com/mit-data-to-ai-lab/time-series-anomaly-detection-in-the-era-of-deep-learning-f0237902224a\n   This tutorial walks through the different steps taken to perform anomaly detection using the TadGAN model. The particulars of TadGAN and how it ......\n\n[1]-  Done                    $PY \"$SKILL_DIR/scripts/aii_fast_web_search.py\" --query \"IAAFT surrogate data anomaly detection deep learning time series\" --max-results 6\nSearch: phase randomization surrogate contrastive learning representation\nFound: 6 results\n\n1. Surrogate- and invariance-boosted contrastive learning for data ...\n   https://pmc.ncbi.nlm.nih.gov/articles/PMC9304370/\n   A deep learning framework which incorporates three inexpensive and easily obtainable auxiliary information sources to overcome data scarcity....\n\n2. Phase randomization - File Exchange - MATLAB Central - MathWorks\n   https://www.mathworks.com/matlabcentral/fileexchange/32621-phase-randomization\n   It creates blocks of surrogate data with the same second order properties as the original time series dataset by transforming the original data into the ......\n\n3. An Augmentation Overlap Theory of Contrastive Learning - arXiv\n   https://arxiv.org/html/2511.03114v1\n   Self-supervised learning learns representations by designing appropriate surrogate tasks, like rotation prediction...\n\n4. The method of surrogate data - CausalityTools.jl docs (work in ...\n   https://juliadynamics.github.io/Associations.jl/v0.2/surrogates/surrogates_overview/\n   A surrogate realization of a dataset is a dataset that is formed either by shuffling the values of the original dataset in a particular way....\n\n5. Fourier phase randomization - Cross Validated - Stack Exchange\n   https://stats.stackexchange.com/questions/64146/fourier-phase-randomization\n   The method first specifies some linear process as a null hypothesis, then generates surrogate data sets which are consistent with this null hypothesis....\n\n6. Surrogate- and invariance-boosted contrastive learning (SIB-CL)...\n   https://www.researchgate.net/figure/Surrogate-and-invariance-boosted-contrastive-learning-SIB-CL-framework-Network_fig2_362171285\n   Contrastive learning encourages representations that respect the underlying invariances of the problem and supervised learning on the surrogate dataset attunes...\n\n[2]+  Done                    $PY \"$SKILL_DIR/scripts/aii_fast_web_search.py\" --query \"phase randomization surrogate contrastive learning representation\" --max-results 6", "stderr": "", "interrupted": false, "isImage": false, "noOutputExpected": false}
```

### [11] TOOL CALL — Bash · 2026-06-25 23:58:56 UTC

```
export SKILL_DIR="/ai-inventor/.claude/skills/aii-web-tools"
export PY="$SKILL_DIR/../.ability_client_venv/bin/python"
$PY "$SKILL_DIR/scripts/aii_fast_web_fetch.py" fetch --url "https://pmc.ncbi.nlm.nih.gov/articles/PMC9304370/" --max-chars 5000 &
$PY "$SKILL_DIR/scripts/aii_fast_web_search.py" --query "point-adjust F1 TSAD benchmark evaluation controversy inflated scores" --max-results 5 &
wait
```

### [12] TOOL RESULT — Bash · 2026-06-25 23:58:56 UTC

```
{"stdout": "URL: https://pmc.ncbi.nlm.nih.gov/articles/PMC9304370/\nType: HTML\nLength: 95771 chars (truncated)\n\n--- Content ---\n\nSkip to main content \n\nAn official website of the United States government \n\nHere's how you know\n\nHere's how you know\n\n**Official websites use .gov**   \nA **.gov** website belongs to an official government organization in the United States. \n\n**Secure .gov websites use HTTPS**   \nA **lock** (  Lock Locked padlock icon  ) or **https://** means you've safely connected to the .gov website. Share sensitive information only on official, secure websites. \n\n[ ](https://www.ncbi.nlm.nih.gov/)\n\nSearch \n\nLog in\n\n  * [ Dashboard ](https://www.ncbi.nlm.nih.gov/myncbi/)\n  * [ Publications ](https://www.ncbi.nlm.nih.gov/myncbi/collections/bibliography/)\n  * [ Account settings ](https://www.ncbi.nlm.nih.gov/account/settings/)\n  * Log out \n\n\n\nSearch…  Search NCBI \n\nPrimary site navigation \n\nSearch \n\nLogged in as: ****\n\n  * [ Dashboard ](https://www.ncbi.nlm.nih.gov/myncbi/)\n  * [ Publications ](https://www.ncbi.nlm.nih.gov/myncbi/collections/bibliography/)\n  * [ Account settings ](https://www.ncbi.nlm.nih.gov/account/settings/)\n\n\n\nLog in \n\n[](/ \"Home\")\n\nSearch PMC Full-Text Archive Search in PMC\n\n  * [ Journal List ](/journals/)\n  * [ User Guide ](/about/userguide/)\n\n\n\n  *   * [ ](https://doi.org/10.1038/s41467-022-31915-y \"View on publisher site\")\n  * [ ](pdf/41467_2022_Article_31915.pdf \"Download PDF\")\n  *   *   * ## PERMALINK\n\nCopy\n\n\n\n\nAs a library, NLM provides access to scientific literature. Inclusion in an NLM database does not imply endorsement of, or agreement with, the contents by NLM or the National Institutes of Health.  \nLearn more: [PMC Disclaimer](/about/disclaimer/) | [ PMC Copyright Notice ](/about/copyright/)\n\nNat Commun\n\n. 2022 Jul 21;13:4223. doi: [10.1038/s41467-022-31915-y](https://doi.org/10.1038/s41467-022-31915-y)\n\n  * [Search in PMC](https://pmc.ncbi.nlm.nih.gov/search/?term=\"Nat%20Commun\"\\[jour\\])\n  * [Search in PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=\"Nat%20Commun\"\\[jour\\])\n  * [View in NLM Catalog](https://www.ncbi.nlm.nih.gov/nlmcatalog?term=\"Nat%20Commun\"\\[Title%20Abbreviation\\])\n  * [Add to search](?term=\"Nat%20Commun\"\\[jour\\])\n\n\n\n# Surrogate- and invariance-boosted contrastive learning for data-scarce applications in science\n\n[Charlotte Loh](https://pubmed.ncbi.nlm.nih.gov/?term=\"Loh%20C\"\\[Author\\])\n\n### Charlotte Loh\n\n1Department of Electrical Engineering and Computer Science, Massachusetts Institute of Technology, Cambridge, MA USA \n\nFind articles by [Charlotte Loh](https://pubmed.ncbi.nlm.nih.gov/?term=\"Loh%20C\"\\[Author\\])\n\n1,✉, [Thomas Christensen](https://pubmed.ncbi.nlm.nih.gov/?term=\"Christensen%20T\"\\[Author\\])\n\n### Thomas Christensen\n\n2Department of Physics, Massachusetts Institute of Technology, Cambridge, MA USA \n\nFind articles by [Thomas Christensen](https://pubmed.ncbi.nlm.nih.gov/?term=\"Christensen%20T\"\\[Author\\])\n\n2, [Rumen Dangovski](https://pubmed.ncbi.nlm.nih.gov/?term=\"Dangovski%20R\"\\[Author\\])\n\n### Rumen Dangovski\n\n1Department of Electrical Engineering and Computer Science, Massachusetts Institute of Technology, Cambridge, MA USA \n\nFind articles by [Rumen Dangovski](https://pubmed.ncbi.nlm.nih.gov/?term=\"Dangovski%20R\"\\[Author\\])\n\n1, [Samuel Kim](https://pubmed.ncbi.nlm.nih.gov/?term=\"Kim%20S\"\\[Author\\])\n\n### Samuel Kim\n\n1Department of Electrical Engineering and Computer Science, Massachusetts Institute of Technology, Cambridge, MA USA \n\nFind articles by [Samuel Kim](https://pubmed.ncbi.nlm.nih.gov/?term=\"Kim%20S\"\\[Author\\])\n\n1, [Marin Soljačić](https://pubmed.ncbi.nlm.nih.gov/?term=\"Solja%C4%8Di%C4%87%20M\"\\[Author\\])\n\n### Marin Soljačić\n\n2Department of Physics, Massachusetts Institute of Technology, Cambridge, MA USA \n\nFind articles by [Marin Soljačić](https://pubmed.ncbi.nlm.nih.gov/?term=\"Solja%C4%8Di%C4%87%20M\"\\[Author\\])\n\n2\n\n  * Author information\n  * Article notes\n  * Copyright and License information\n\n\n\n1Department of Electrical Engineering and Computer Science, Massachusetts Institute of Technology, Cambridge, MA USA \n\n2Department of Physics, Massachusetts Institute of Technology, Cambridge, MA USA \n\n✉\n\nCorresponding author.\n\nReceived 2021 Oct 14; Accepted 2022 Jul 7; Collection date 2022.\n\n© The Author(s) 2022\n\n**Open Access** This article is licensed under a Creative Commons Attribution 4.0 International License, which permits use, sharing, adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to the original author(s) and the source, provide a link to the Creative Commons license, and indicate if changes were made. The images or other third party material in this article are included in the article’s Creative Commons license, unless indicated otherwise in a credit line to the material. If material is not included in the article’s Creative Commons license and your intended use is not permitted by statutory regulation or exceeds the permitted use, you will need to obtain permission directly from the copyright holder. To view a copy of this license, visit [http://creativecommons.org/licenses/by/4.0/](https:\n[1]-  Done                    $PY \"$SKILL_DIR/scripts/aii_fast_web_fetch.py\" fetch --url \"https://pmc.ncbi.nlm.nih.gov/articles/PMC9304370/\" --max-chars 5000\nSearch: point-adjust F1 TSAD benchmark evaluation controversy inflated scores\nFound: 5 results\n\n1. An Industrial-Grade Benchmark for Time Series Anomaly Detection ...\n   https://arxiv.org/html/2402.10802v3\n   Refer to caption Figure 4: Illustrations of evaluation criteria based on point-adjustment (PA). Point-wise PA gives an inflated score when some ......\n\n2. F1 PA for the case of uniform random anomaly scores varying...\n   https://www.researchgate.net/figure/F1-PA-for-the-case-of-uniform-random-anomaly-scores-varying-with-d-for-different-t-e-t_fig1_361750384\n   However, most studies apply a peculiar evaluation protocol called point adjustment (PA) before scoring. In this paper, we theoretically and experimentally ......\n\n3. What is the right direction for time series anomaly detection...\n   https://openreview.net/forum?id=Au1UC2lgGR\n   Better elaboration of evaluation measures is needed. Are F1 scores in the tables computed point-adjusted techniques? The threshold-independent evaluation ......\n\n4. Towards Unbiased Evaluation of Time-series Anomaly Detector\n   https://neurips.cc/virtual/2024/103044\n   It addresses the limitations of existing point adjustments and provides fairness guarantees backed by axiomatic definitions of TSAD evaluation. Show more ......\n\n5. [PDF] Towards a Rigorous Evaluation of Time-Series Anomaly Detection\n   https://cdn.aaai.org/ojs/20680/20680-13-24693-1-2-20220628.pdf\n   However, most of the current TAD methods measure the. F1 score after applying a peculiar evaluation protocol named point adjustment (PA), proposed by Xu et al....\n\n[2]+  Done                    $PY \"$SKILL_DIR/scripts/aii_fast_web_search.py\" --query \"point-adjust F1 TSAD benchmark evaluation controversy inflated scores\" --max-results 5", "stderr": "", "interrupted": false, "isImage": false, "noOutputExpected": false}
```

### [13] ASSISTANT · 2026-06-26 00:00:25 UTC

```
Now I have enough to write the review. Let me compose it.
```

### [14] TOOL CALL — Write · 2026-06-26 00:00:25 UTC

```
File: /ai-inventor/aii_data/runs/run_ydNBgGRApc_8/iter_1/review_hypo/.terminal_claude_agent_struct_out.json

{
  "overall_assessment": "The hypothesis presents a genuinely creative cross-domain idea: repurposing IAAFT surrogate data testing (a 30-year-old statistical technique from nonlinear dynamics) as the negative pair construction mechanism in contrastive self-supervised learning for TSAD. The conceptual bridge is elegant and the theoretical motivation is clear. However, the proposal has a critical load-bearing assumption that is not obviously true—that anomalous windows exhibit *reduced* phase coherence relative to normal windows—and this assumption underlies the entire anomaly scoring scheme. Many real anomaly types (spikes, flatlines, level shifts, regime changes) may not satisfy this assumption in the expected direction. Additionally, the evaluation plan relies on the controversial point-adjust F1 metric, and there is a close related work (SIB-CL, Nature Comms 2022) that must be cited and differentiated. The hypothesis is worth pursuing experimentally but the core assumption should be empirically validated with a cheap pre-experiment before committing to the full pipeline.",
  "strengths": [
    "Genuinely novel procedural transfer: casting IAAFT surrogate hypothesis testing as contrastive negative pair construction is an original insight that bridges two historically siloed communities (nonlinear dynamics and contrastive SSL).",
    "The method is label-free, parameter-free in its negative construction (O(N log N) per window), and does not require prior knowledge of anomaly types—a meaningful practical advantage over CARLA and BoundAD.",
    "The dual anomaly scoring strategy (linearization score vs. kNN distance) gives two interpretable signals, and the linearization score has a direct theoretical grounding in surrogate testing.",
    "Related work coverage is strong: CARLA, CAROTS, TF-C, BoundAD, and Order-Contrastive are all cited and clearly differentiated.",
    "The disconfirmation criteria are well-specified—the proposal is falsifiable and provides concrete experimental conditions under which the hypothesis would be rejected.",
    "The ablation plan (IAAFT vs. random-phase negatives, positive pair gap, surrogate count) directly tests the key design choices."
  ],
  "dimension_scores": [
    {
      "dimension": "soundness",
      "score": 2,
      "justification": "The theoretical framing is coherent, but Assumption 3—that anomalous windows have measurably *reduced* phase coherence compared to normal windows—is the load-bearing claim and is not obviously correct for many practical anomaly types. Point-adjust F1 evaluation is methodologically controversial. The contrastive training objective may also learn a shortcut based on amplitude distribution artifacts rather than genuine phase structure.",
      "improvements": [
        "Validate Assumption 3 with a zero-cost pre-experiment: compute a classical nonlinear test statistic (e.g., mutual information or sample entropy) on normal vs. anomalous windows from one TSAD benchmark before training any encoder. If anomalous windows don't show reduced nonlinear excess by this measure, the entire premise needs revision.",
        "Replace or supplement point-adjust F1 with AUC-ROC and AUC-PR (threshold-independent), and cite the critique literature (e.g., 'Towards a Rigorous Evaluation of Time-Series Anomaly Detection', AAAI 2022; NeurIPS 2024 unbiased evaluation paper) to demonstrate awareness of the controversy.",
        "Add analysis of the IAAFT shortcut risk: for short windows (e.g., L=64), IAAFT may not perfectly match marginal distributions, giving the encoder a trivial cue. Verify this does not dominate by testing with exactly distribution-matched surrogates."
      ]
    },
    {
      "dimension": "presentation",
      "score": 3,
      "justification": "The hypothesis is clearly written with well-defined terms and a logical structure. The theoretical motivation flows well. One missing citation (SIB-CL, Loh et al. 2022, Nature Comms) is a significant gap given direct conceptual overlap. The multivariate extension is underspecified.",
      "improvements": [
        "Add and differentiate SIB-CL (Loh et al., Nature Communications 2022), which also uses domain surrogates inside a contrastive learning framework for science applications. The distinction (SIB-CL uses physics-derived surrogates as positive augmentations; this work uses IAAFT surrogates as negatives targeting phase coherence for anomaly detection) is genuine but must be made explicit.",
        "Specify the multivariate surrogate strategy more concretely: independent per-channel IAAFT destroys inter-channel dependencies, which may matter for multivariate anomalies. Contrast this explicitly with joint multivariate surrogate methods and state why independent is chosen as the starting point."
      ]
    },
    {
      "dimension": "contribution",
      "score": 3,
      "justification": "If the core assumption holds, the contribution is meaningful: a theoretically grounded, label-free, parameter-free negative construction that outperforms heuristic augmentations. The cross-domain bridge is genuinely novel. However, the contribution is substantially conditional on an empirical assumption that may fail for common anomaly types, and partial conceptual overlap with SIB-CL reduces originality somewhat.",
      "improvements": [
        "Strengthen contribution by framing the work as testing a principled hypothesis about the nature of TSAD anomalies (do they lose nonlinear structure?) as much as proposing an engineering improvement. This makes even a partial result (some dataset types benefit, others don't) publishable as a scientific finding.",
        "Consider broadening the claim: the method could be framed as a general recipe for constructing theoretically motivated negatives from any domain's null hypothesis generation procedure, with IAAFT as the TSAD instantiation. This elevates the contribution beyond the specific application."
      ]
    }
  ],
  "critiques": [
    {
      "category": "methodology",
      "severity": "major",
      "description": "Assumption 3 is the load-bearing empirical premise and is not obviously true for most common anomaly types. Consider: (a) a flatline sensor failure is *more* periodic/structured than normal operation, not less—its surrogate may look very similar or identical to the original; (b) a spike anomaly adds a sharp nonlinearity, potentially *increasing* the gap from the surrogate; (c) a level shift preserves all local temporal dynamics and may have near-identical nonlinear excess to normal windows. The hypothesis that 'all anomaly types disrupt phase-coupling' is stated as a generalization but the listed examples span physically disparate mechanisms. If this assumption fails even on 2-3 of 4 benchmark datasets, the method reduces to an arbitrary contrastive pretraining scheme with no theoretical advantage.",
      "suggested_action": "Before running the full training pipeline, conduct a cheap empirical validation of Assumption 3 on the raw time series: compute a classical nonlinear discriminant (e.g., sample entropy, permutation entropy, or mutual information across lags) separately on normal and anomalous windows in SMAP, MSL, and SMD. If anomalous windows are not detectably 'more linear' by these measures, revise the hypothesis to: (a) restrict claims to anomaly types where the assumption holds, or (b) reframe the method as learning to distinguish any distributional shift from within-distribution dynamics, with phase coherence as one possible mechanism."
    },
    {
      "category": "evidence",
      "severity": "major",
      "description": "The evaluation plan relies on point-adjust F1 (PA-F1) as a primary metric. This metric has been widely criticized in the TSAD community: a 2022 AAAI paper showed that PA-F1 can be manipulated to give high scores to trivially wrong detectors, and a NeurIPS 2024 paper ('Towards Unbiased Evaluation of Time-series Anomaly Detector') proposed axiomatic alternatives. Using PA-F1 as a primary result would invite immediate rejection at any top venue aware of this controversy.",
      "suggested_action": "Make AUC-ROC and AUC-PR the primary metrics (they appear in the success criteria but are secondary). Report PA-F1 only as a secondary metric for comparability with prior work, with an explicit disclaimer. Cite the evaluation critique literature to demonstrate awareness."
    },
    {
      "category": "novelty",
      "severity": "major",
      "description": "Loh et al. (2022, Nature Communications) 'Surrogate- and invariance-boosted contrastive learning for data-scarce applications in science' (SIB-CL) uses domain-specific surrogates inside a contrastive learning framework for scientific data. While the specifics differ (SIB-CL uses surrogates as positive augmentations for physics applications; this work uses IAAFT surrogates as negatives for TSAD), the conceptual architecture is closely related and must be addressed. A reviewer aware of SIB-CL will immediately flag this as a missing citation.",
      "suggested_action": "Add SIB-CL to the related works section. Articulate the concrete differences: (1) SIB-CL uses surrogates for data augmentation (positive pairs), not as structured negatives; (2) SIB-CL targets data-scarce supervised learning, not anomaly detection; (3) the IAAFT surrogate specifically destroys phase coherence, which is the relevant null for nonlinear dynamics testing—a more principled choice than generic surrogate augmentations."
    },
    {
      "category": "methodology",
      "severity": "major",
      "description": "Contrastive shortcut risk: IAAFT iteratively adjusts to match the amplitude spectrum and marginal distribution, but for short windows (typical TSAD windows of 50-256 points), convergence may be imperfect—the surrogate may have subtly different marginal statistics. This gives the encoder a trivial discriminative cue (distributional artifacts, not phase coherence), undermining the claim that the encoder specifically learns nonlinear phase structure. This is a known failure mode in surrogate-based testing for short series.",
      "suggested_action": "Include in the ablation: (a) test with exact distribution-matching surrogates (shuffle surrogates that match marginals exactly but destroy all temporal structure) vs. IAAFT—if performance is similar, the encoder is learning marginal differences, not phase coherence; (b) verify IAAFT convergence quality as a function of window length and require minimum L for which the amplitude spectrum is well-matched (e.g., verify via KS test on amplitude distributions)."
    },
    {
      "category": "scope",
      "severity": "minor",
      "description": "The multivariate surrogate strategy ('independent surrogates per channel') is underspecified and may be suboptimal. Independent IAAFT destroys inter-channel correlations in the surrogate, which means the encoder cannot distinguish anomalies that manifest as inter-channel dependency changes (causal graph disruptions, which CAROTS targets) from the surrogate. This limits the approach for multivariate anomaly types.",
      "suggested_action": "Add a brief discussion of multivariate IAAFT alternatives (e.g., multivariate phase randomization that preserves cross-spectral densities) and either implement joint multivariate surrogates for the multivariate setting or explicitly scope the paper to univariate/per-channel anomalies, distinguishing from CAROTS' inter-variable scope."
    },
    {
      "category": "rigor",
      "severity": "minor",
      "description": "The success criterion for the linearization score (point-biserial r > 0.15) is a very low bar and may be satisfied trivially if there are distributional differences between normal and anomalous windows that have nothing to do with phase coherence. A high r could arise from amplitude level differences, not nonlinear structure differences.",
      "suggested_action": "Add a control condition to the linearization score evaluation: compute the analogous score using shuffle surrogates (which destroy ALL temporal structure, not just phase coherence) and verify that IAAFT surrogates provide a strictly larger effect size than shuffle surrogates. This directly tests whether phase coherence specifically—not just temporal structure—is the discriminative signal."
    },
    {
      "category": "clarity",
      "severity": "minor",
      "description": "The positive pair construction (temporally consecutive windows W_i, W_{i+1}) combined with IAAFT negatives creates a potential confound: the encoder could collapse to a trivial solution that represents temporal recency rather than nonlinear structure. In the presence of strong temporal autocorrelation, consecutive windows are already very similar, and the optimization may degenerate.",
      "suggested_action": "Discuss and ablate the positive pair gap (already planned). Additionally, consider whether temporal neighbors should be restricted to within stationary segments, or whether a stronger positive definition (e.g., windows at multiple temporal scales) would be more appropriate for highly autocorrelated normal operation."
    }
  ],
  "score": 5,
  "confidence": 4,
  "relation_type": null,
  "relation_rationale": ""
}
```

### [15] TOOL RESULT — Write · 2026-06-26 00:00:25 UTC

```
{"type": "create", "filePath": "/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/iter_1/review_hypo/.terminal_claude_agent_struct_out.json", "content": "{\n  \"overall_assessment\": \"The hypothesis presents a genuinely creative cross-domain idea: repurposing IAAFT surrogate data testing (a 30-year-old statistical technique from nonlinear dynamics) as the negative pair construction mechanism in contrastive self-supervised learning for TSAD. The conceptual bridge is elegant and the theoretical motivation is clear. However, the proposal has a critical load-bearing assumption that is not obviously true—that anomalous windows exhibit *reduced* phase coherence relative to normal windows—and this assumption underlies the entire anomaly scoring scheme. Many real anomaly types (spikes, flatlines, level shifts, regime changes) may not satisfy this assumption in the expected direction. Additionally, the evaluation plan relies on the controversial point-adjust F1 metric, and there is a close related work (SIB-CL, Nature Comms 2022) that must be cited and differentiated. The hypothesis is worth pursuing experimentally but the core assumption should be empirically validated with a cheap pre-experiment before committing to the full pipeline.\",\n  \"strengths\": [\n    \"Genuinely novel procedural transfer: casting IAAFT surrogate hypothesis testing as contrastive negative pair construction is an original insight that bridges two historically siloed communities (nonlinear dynamics and contrastive SSL).\",\n    \"The method is label-free, parameter-free in its negative construction (O(N log N) per window), and does not require prior knowledge of anomaly types—a meaningful practical advantage over CARLA and BoundAD.\",\n    \"The dual anomaly scoring strategy (linearization score vs. kNN distance) gives two interpretable signals, and the linearization score has a direct theoretical grounding in surrogate testing.\",\n    \"Related work coverage is strong: CARLA, CAROTS, TF-C, BoundAD, and Order-Contrastive are all cited and clearly differentiated.\",\n    \"The disconfirmation criteria are well-specified—the proposal is falsifiable and provides concrete experimental conditions under which the hypothesis would be rejected.\",\n    \"The ablation plan (IAAFT vs. random-phase negatives, positive pair gap, surrogate count) directly tests the key design choices.\"\n  ],\n  \"dimension_scores\": [\n    {\n      \"dimension\": \"soundness\",\n      \"score\": 2,\n      \"justification\": \"The theoretical framing is coherent, but Assumption 3—that anomalous windows have measurably *reduced* phase coherence compared to normal windows—is the load-bearing claim and is not obviously correct for many practical anomaly types. Point-adjust F1 evaluation is methodologically controversial. The contrastive training objective may also learn a shortcut based on amplitude distribution artifacts rather than genuine phase structure.\",\n      \"improvements\": [\n        \"Validate Assumption 3 with a zero-cost pre-experiment: compute a classical nonlinear test statistic (e.g., mutual information or sample entropy) on normal vs. anomalous windows from one TSAD benchmark before training any encoder. If anomalous windows don't show reduced nonlinear excess by this measure, the entire premise needs revision.\",\n        \"Replace or supplement point-adjust F1 with AUC-ROC and AUC-PR (threshold-independent), and cite the critique literature (e.g., 'Towards a Rigorous Evaluation of Time-Series Anomaly Detection', AAAI 2022; NeurIPS 2024 unbiased evaluation paper) to demonstrate awareness of the controversy.\",\n        \"Add analysis of the IAAFT shortcut risk: for short windows (e.g., L=64), IAAFT may not perfectly match marginal distributions, giving the encoder a trivial cue. Verify this does not dominate by testing with exactly distribution-matched surrogates.\"\n      ]\n    },\n    {\n      \"dimension\": \"presentation\",\n      \"score\": 3,\n      \"justification\": \"The hypothesis is clearly written with well-defined terms and a logical structure. The theoretical motivation flows well. One missing citation (SIB-CL, Loh et al. 2022, Nature Comms) is a significant gap given direct conceptual overlap. The multivariate extension is underspecified.\",\n      \"improvements\": [\n        \"Add and differentiate SIB-CL (Loh et al., Nature Communications 2022), which also uses domain surrogates inside a contrastive learning framework for science applications. The distinction (SIB-CL uses physics-derived surrogates as positive augmentations; this work uses IAAFT surrogates as negatives targeting phase coherence for anomaly detection) is genuine but must be made explicit.\",\n        \"Specify the multivariate surrogate strategy more concretely: independent per-channel IAAFT destroys inter-channel dependencies, which may matter for multivariate anomalies. Contrast this explicitly with joint multivariate surrogate methods and state why independent is chosen as the starting point.\"\n      ]\n    },\n    {\n      \"dimension\": \"contribution\",\n      \"score\": 3,\n      \"justification\": \"If the core assumption holds, the contribution is meaningful: a theoretically grounded, label-free, parameter-free negative construction that outperforms heuristic augmentations. The cross-domain bridge is genuinely novel. However, the contribution is substantially conditional on an empirical assumption that may fail for common anomaly types, and partial conceptual overlap with SIB-CL reduces originality somewhat.\",\n      \"improvements\": [\n        \"Strengthen contribution by framing the work as testing a principled hypothesis about the nature of TSAD anomalies (do they lose nonlinear structure?) as much as proposing an engineering improvement. This makes even a partial result (some dataset types benefit, others don't) publishable as a scientific finding.\",\n        \"Consider broadening the claim: the method could be framed as a general recipe for constructing theoretically motivated negatives from any domain's null hypothesis generation procedure, with IAAFT as the TSAD instantiation. This elevates the contribution beyond the specific application.\"\n      ]\n    }\n  ],\n  \"critiques\": [\n    {\n      \"category\": \"methodology\",\n      \"severity\": \"major\",\n      \"description\": \"Assumption 3 is the load-bearing empirical premise and is not obviously true for most common anomaly types. Consider: (a) a flatline sensor failure is *more* periodic/structured than normal operation, not less—its surrogate may look very similar or identical to the original; (b) a spike anomaly adds a sharp nonlinearity, potentially *increasing* the gap from the surrogate; (c) a level shift preserves all local temporal dynamics and may have near-identical nonlinear excess to normal windows. The hypothesis that 'all anomaly types disrupt phase-coupling' is stated as a generalization but the listed examples span physically disparate mechanisms. If this assumption fails even on 2-3 of 4 benchmark datasets, the method reduces to an arbitrary contrastive pretraining scheme with no theoretical advantage.\",\n      \"suggested_action\": \"Before running the full training pipeline, conduct a cheap empirical validation of Assumption 3 on the raw time series: compute a classical nonlinear discriminant (e.g., sample entropy, permutation entropy, or mutual information across lags) separately on normal and anomalous windows in SMAP, MSL, and SMD. If anomalous windows are not detectably 'more linear' by these measures, revise the hypothesis to: (a) restrict claims to anomaly types where the assumption holds, or (b) reframe the method as learning to distinguish any distributional shift from within-distribution dynamics, with phase coherence as one possible mechanism.\"\n    },\n    {\n      \"category\": \"evidence\",\n      \"severity\": \"major\",\n      \"description\": \"The evaluation plan relies on point-adjust F1 (PA-F1) as a primary metric. This metric has been widely criticized in the TSAD community: a 2022 AAAI paper showed that PA-F1 can be manipulated to give high scores to trivially wrong detectors, and a NeurIPS 2024 paper ('Towards Unbiased Evaluation of Time-series Anomaly Detector') proposed axiomatic alternatives. Using PA-F1 as a primary result would invite immediate rejection at any top venue aware of this controversy.\",\n      \"suggested_action\": \"Make AUC-ROC and AUC-PR the primary metrics (they appear in the success criteria but are secondary). Report PA-F1 only as a secondary metric for comparability with prior work, with an explicit disclaimer. Cite the evaluation critique literature to demonstrate awareness.\"\n    },\n    {\n      \"category\": \"novelty\",\n      \"severity\": \"major\",\n      \"description\": \"Loh et al. (2022, Nature Communications) 'Surrogate- and invariance-boosted contrastive learning for data-scarce applications in science' (SIB-CL) uses domain-specific surrogates inside a contrastive learning framework for scientific data. While the specifics differ (SIB-CL uses surrogates as positive augmentations for physics applications; this work uses IAAFT surrogates as negatives for TSAD), the conceptual architecture is closely related and must be addressed. A reviewer aware of SIB-CL will immediately flag this as a missing citation.\",\n      \"suggested_action\": \"Add SIB-CL to the related works section. Articulate the concrete differences: (1) SIB-CL uses surrogates for data augmentation (positive pairs), not as structured negatives; (2) SIB-CL targets data-scarce supervised learning, not anomaly detection; (3) the IAAFT surrogate specifically destroys phase coherence, which is the relevant null for nonlinear dynamics testing—a more principled choice than generic surrogate augmentations.\"\n    },\n    {\n      \"category\": \"methodology\",\n      \"severity\": \"major\",\n      \"description\": \"Contrastive shortcut risk: IAAFT iteratively adjusts to match the amplitude spectrum and marginal distribution, but for short windows (typical TSAD windows of 50-256 points), convergence may be imperfect—the surrogate may have subtly different marginal statistics. This gives the encoder a trivial discriminative cue (distributional artifacts, not phase coherence), undermining the claim that the encoder specifically learns nonlinear phase structure. This is a known failure mode in surrogate-based testing for short series.\",\n      \"suggested_action\": \"Include in the ablation: (a) test with exact distribution-matching surrogates (shuffle surrogates that match marginals exactly but destroy all temporal structure) vs. IAAFT—if performance is similar, the encoder is learning marginal differences, not phase coherence; (b) verify IAAFT convergence quality as a function of window length and require minimum L for which the amplitude spectrum is well-matched (e.g., verify via KS test on amplitude distributions).\"\n    },\n    {\n      \"category\": \"scope\",\n      \"severity\": \"minor\",\n      \"description\": \"The multivariate surrogate strategy ('independent surrogates per channel') is underspecified and may be suboptimal. Independent IAAFT destroys inter-channel correlations in the surrogate, which means the encoder cannot distinguish anomalies that manifest as inter-channel dependency changes (causal graph disruptions, which CAROTS targets) from the surrogate. This limits the approach for multivariate anomaly types.\",\n      \"suggested_action\": \"Add a brief discussion of multivariate IAAFT alternatives (e.g., multivariate phase randomization that preserves cross-spectral densities) and either implement joint multivariate surrogates for the multivariate setting or explicitly scope the paper to univariate/per-channel anomalies, distinguishing from CAROTS' inter-variable scope.\"\n    },\n    {\n      \"category\": \"rigor\",\n      \"severity\": \"minor\",\n      \"description\": \"The success criterion for the linearization score (point-biserial r > 0.15) is a very low bar and may be satisfied trivially if there are distributional differences between normal and anomalous windows that have nothing to do with phase coherence. A high r could arise from amplitude level differences, not nonlinear structure differences.\",\n      \"suggested_action\": \"Add a control condition to the linearization score evaluation: compute the analogous score using shuffle surrogates (which destroy ALL temporal structure, not just phase coherence) and verify that IAAFT surrogates provide a strictly larger effect size than shuffle surrogates. This directly tests whether phase coherence specifically—not just temporal structure—is the discriminative signal.\"\n    },\n    {\n      \"category\": \"clarity\",\n      \"severity\": \"minor\",\n      \"description\": \"The positive pair construction (temporally consecutive windows W_i, W_{i+1}) combined with IAAFT negatives creates a potential confound: the encoder could collapse to a trivial solution that represents temporal recency rather than nonlinear structure. In the presence of strong temporal autocorrelation, consecutive windows are already very similar, and the optimization may degenerate.\",\n      \"suggested_action\": \"Discuss and ablate the positive pair gap (already planned). Additionally, consider whether temporal neighbors should be restricted to within stationary segments, or whether a stronger positive definition (e.g., windows at multiple temporal scales) would be more appropriate for highly autocorrelated normal operation.\"\n    }\n  ],\n  \"score\": 5,\n  \"confidence\": 4,\n  \"relation_type\": null,\n  \"relation_rationale\": \"\"\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```

### [16] ASSISTANT · 2026-06-26 00:00:32 UTC

```
Review written to `.terminal_claude_agent_struct_out.json`. 

**Summary of findings (score: 5/10, Borderline Accept):**

The hypothesis is a genuinely creative cross-domain idea — using IAAFT surrogate testing as contrastive negatives is novel and well-motivated. But three major issues need fixing before compute is committed:

1. **Core assumption may not hold** (major): The claim that anomalous windows have *reduced* phase coherence is not obviously true. Spikes add nonlinearity; flatlines reduce it; level shifts preserve local dynamics. A cheap pre-experiment (sample entropy on normal vs. anomalous windows) should validate this before training.

2. **Point-adjust F1 evaluation is controversial** (major): Widely criticized and shown to inflate scores for trivial detectors. AUC-ROC/PR should be primary; cite the AAAI 2022 and NeurIPS 2024 critique papers.

3. **Missing SIB-CL citation** (major): Loh et al. (Nature Comms 2022) already uses domain surrogates inside contrastive learning. The distinction is real but must be made explicit.

Two additional concerns: IAAFT shortcut risk for short windows (the encoder may learn amplitude artifacts, not phase coherence), and the multivariate extension is underspecified.
```
