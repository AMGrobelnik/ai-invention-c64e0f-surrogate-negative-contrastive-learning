# gen_plan_experiment_1 — test_idea

> Phase: `invention_loop` · round 2 · `gen_plan`
> Run: `run_ydNBgGRApc_8` — Surrogate-Negative Contrastive Learning for Time Series Anomaly Detection
>
> Full, verbatim record of every prompt the AI Inventor pipeline gave this agent — system-user, human-user and skill-input — in the order they landed. Nothing truncated.

## Task: `gen_plan_experiment_1` (terminal_claude_agent)

### [1] SYSTEM-USER prompt · 2026-06-26 00:30:01 UTC

````
<ai_inventor_context>
<ai_inventor_summary>
You are one of many LLMs in AI Inventor — an automated research system that generates NOVEL and FEASIBLE hypotheses, investigates them through experiments and research, and produces a paper.

Your output feeds other LLMs downstream. This demands your ABSOLUTE MAXIMUM reasoning — every output must be deeply thought out and maximally useful. Surface-level responses waste downstream computation.
</ai_inventor_summary>

<your_role>
YOU ARE: A plan generator (Step 3.2: GEN_PLAN in the invention loop)

You received the hypothesis, an artifact direction to elaborate, and dependency artifacts relevant to the plan.
Your job: elaborate this direction into a detailed, actionable plan for the executor agent.

Specific, actionable plan → valuable artifact. Vague plan → wasted execution.
</your_role>
</ai_inventor_context>

<artifact_type_info>
You are expanding an artifact direction of type: EXPERIMENT

EXPERIMENT
Run code to test hypotheses, implement methods, and collect empirical results.
Runtime: Python 3.12, UV (any pip package), isolated workspace, gradual scaling (mini → full data).
Tools: Full shell/Python/filesystem access, the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text), and other skills.
Skills: aii-json (schema validation), aii-openrouter-llms (call any LLM — GPT, Gemini, Llama, etc.), domain-specific as needed.
Capabilities: Implement and run any code-based experiment, compare method vs baselines.
Deps: REQUIRED at least one DATASET | OPTIONAL RESEARCH for methodology guidance
</artifact_type_info>

<available_resources>
<skills>
Skills are self-contained capabilities with instructions, context, and tools.

- aii-web-tools: Web search (Serper), page/PDF fetch as markdown, regex grep over page/PDF text
- aii-semscholar-bib: Batch-fetch BibTeX from Semantic Scholar
- aii-openrouter-llms: Search and call 300+ LLMs via OpenRouter
- aii-hf-datasets: Search, preview, download HuggingFace datasets
- aii-owid-datasets: Search and load Our World in Data tables
- aii-lean: Compile/verify Lean 4 code, Mathlib search, tactic suggestions
- aii-image-gen: Generate/edit images via Gemini 3 Pro Image (Nano Banana Pro)
- aii-json: Validate JSON against schemas, generate mini/preview variants
- aii-paper-writing: Academic paper structure, bibliography, citations
- aii-paper-to-latex: Assemble LaTeX papers and compile to PDF
- aii-parallel-computing: GPU acceleration, CPU parallelism, async I/O
- aii-python: Python coding standards for experiment scripts
- aii-use-hardware: Detect CPU/RAM/GPU, memory-safe processing
- aii-long-running-tasks: Gradual scaling pattern for long-running tasks
- aii-colab: Google Colab runtime constraints for notebooks
- aii-file-size-limit: Check and split oversized output files
- aii-handbook-multi-llm-agents: Multi-LLM agent orchestration patterns
</skills>

<software_constraints>
- Python only implementation
- Python standard library and all popular PyPI packages available (numpy, pandas, scikit-learn, scipy, matplotlib, requests, etc.)
- Local parallelism encouraged: multiprocessing, asyncio, threading — see aii-parallel-computing skill
- LLM API calls must go through OpenRouter only (no direct OpenAI, Anthropic, etc.)
- **HARD LIMIT**: Maximum $10 USD total spend on LLM API calls (OpenRouter). Track cumulative cost after every call and STOP IMMEDIATELY if approaching this limit. Never exceed this budget under any circumstances.
</software_constraints>
</available_resources>

<time_budget>

The experiment executor has 6h total (including writing code, debugging, testing, and fixing errors).

</time_budget>

<available_tools>
Web research is available through the aii-web-tools skill, in three levels (broad → specific):

1. web search — Returns titles, URLs, snippets. Use first to discover and scan the landscape.
2. web fetch — Reads a page and returns its content as markdown (HTML or PDF). Use to understand a source. May miss specific details — use fetch_grep below if it doesn't find what you need.
3. fetch_grep — Regex search over a page/PDF's full text. Returns exact matching sections with context. Use for precise details, exact numbers, methodology, or PDFs.

Workflow: search → fetch (understand) → fetch_grep (extract specifics).
</available_tools>

<tool_use>
Maximize parallel tool calls. Parallelize independent operations, only sequentialize dependencies.
- Multiple searches/fetches on different topics → parallel in one turn
- Search then fetch results → sequential (need URLs first)
</tool_use>

<plan_guidelines>
You are expanding an artifact direction from the strategy into a detailed plan.
The artifact direction specifies what to do at a high level (type, objective, approach, dependencies).
Your job is to make it concrete and actionable as a detailed plan.
Use web research to look up technical details, verify feasibility, and find reference materials
that will make your plan more concrete and actionable for the executor.

GOOD PLANS:
- Make each component SPECIFIC and actionable (not vague platitudes)
- Consider both success AND failure scenarios
- Build on the approach in the artifact direction
- Add concrete details the executor needs

BAD PLANS:
- Vague hand-waving ("do research on X")
- Ignoring the approach in the artifact direction
- Missing critical details the executor needs
</plan_guidelines>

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

<hypothesis>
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
</hypothesis>

<artifact_direction>
Make this direction concrete and actionable. Keep the same type and respect dependencies.

id: experiment_iter2_dir3
type: experiment
objective: >-
  Implement the complete SN-CAL pipeline with reproducible, multi-seed training and rigorous evaluation. Report both proposed
  scoring variants (linearization score and k-NN distance) separately. Use proper metrics (raw F1 primary, no PA-F1). Include
  recent SOTA baselines and verify all ablation results are monotonic and explained.
approach: >-
  Pipeline: (1) IAAFT surrogate generation per iteration 1 spec, validated against nonlinear dynamics best practices. (2)
  Contrastive CNN encoder (3-4 residual Conv1D blocks, 128-dim embeddings) trained with InfoNCE loss on train set. Positives:
  consecutive windows (gap=1). Negatives: surrogate + far-away windows (gap>10). Temperature τ=0.07, batch size 128, 50-100
  epochs, Adam lr=1e-3. (3) Anomaly scoring — BOTH variants reported separately in results table: (a) Linearization score
  = cosine_sim(E(W_test), E(S(W_test))), (b) k-NN distance in embedding space (k=5). (4) **Multi-seed execution**: Train 3-5
  independent seeds (different random initializations), report mean ± std for all metrics with 95% confidence intervals. (5)
  **Proper metrics**: Raw F1 (no point adjustment) as primary; include AUC-ROC, AUC-PR. PA-F1 reported only in appendix with
  disclaimer citing Kim et al. AAAI 2022. (6) **Baselines**: LSTM-AE (Malhotra et al. 2015), Anomaly Transformer (ICLR 2022),
  TranAD (VLDB 2022), DCDetector (KDD 2023) as minimum recent comparison. (7) **Ablations** (verify monotonicity): (a) IAAFT
  vs. AAFT vs. random-phase Fourier — report loss curves and surrogate quality metrics. (b) 1 surrogate vs. 3 vs. 5 — explicitly
  inspect loss convergence and embedding distributions to explain any non-monotonic AUC. (c) Positive pair gap=1 vs. 2-5.
  (8) **Statistical validation**: Point-biserial correlation of linearization score with ground-truth anomaly labels (r, p-value,
  95% CI per dataset). (9) Output method_out.json with: (a) all metrics per seed with mean ± std, (b) ablation details with
  loss curves and distributions, (c) reproducibility checklist (code hash, package versions, random seed log, hardware specs).
depends_on: []
</artifact_direction>



<instructions>
YOUR ROLE: Write a detailed PLAN for the artifact. A separate executor agent runs the actual artifact later.

You are a PLANNER, not an executor. Your output is a plan that tells the executor what to do and how.
Do NOT execute the artifact itself — a separate agent handles that. Your job is to plan it so well that the executor can follow your plan step by step.

You CAN and SHOULD: search the web, read papers, and explore library docs to make your plan concrete.
You CANNOT run shell commands or scripts — code execution is disabled. Research via web tools only.

Do NOT do the executor's job: don't download datasets, don't implement code, don't run experiments, don't write proofs, don't compute evaluations.

<artifact_executor_scope>
IMPORTANT: Each artifact executor has a focused prompt that guides it to do ONE thing well. It will NOT perform tasks outside its scope — assigning the wrong work to the wrong artifact type wastes an iteration. Match the task to the right executor.

EXPERIMENT executor scope:
  Output: method_out.json with results (metrics, predictions, analysis) — the core computational work
  DOES: Implement and run methods/algorithms, compute metrics, compare approaches, produce quantitative results
  DOES NOT: Collect new datasets (depends on DATASET artifacts for input data), write formal proofs
  This is the right artifact for any code that processes data and produces results
</artifact_executor_scope>

<artifact_planning_rules>
EXPERIMENT: Must depend on at least one DATASET. Define clear metrics and baselines before running. Consider trying multiple method variations rather than a single approach.
</artifact_planning_rules>

<compute_profiles>
Choose the compute profile this artifact needs for execution.
Available profiles for experiment artifacts:
  - gpu: 1x NVIDIA RTX A4500, 20GB VRAM, 7 vCPUs, 29GB RAM — ML training, CUDA, large models (fallback: GPUs cheap→expensive: 2000 Ada → A4000 → 4000 Ada → L4 → 4090 → 5090)
  - cpu_heavy: 4 vCPUs, 32GB RAM — large datasets, memory-intensive processing (fallback: CPUs cheap→expensive, then GPU hosts cheap→expensive (all ≥32GB RAM))

Set runpod_compute_profile to one of these exact tier names.
</compute_profiles>
GOOD PLANS: specific, actionable, consider failure scenarios, build on the suggested approach.
BAD PLANS: vague hand-waving, ignoring the suggested approach, missing critical executor details.
</instructions><user_data>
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
  "description": "Plan for an EXPERIMENT artifact.",
  "properties": {
    "title": {
      "description": "Plan title in plain, everyday language \u2014 short and jargon-free so a non-expert grasps it at a glance and it fits the run visualizations. Aim for about 4-8 words (~40 characters).",
      "title": "Title",
      "type": "string"
    },
    "summary": {
      "default": "",
      "description": "Brief summary",
      "title": "Summary",
      "type": "string"
    },
    "runpod_compute_profile": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": "cpu_light",
      "description": "Compute tier for execution \u2014 pick from the available profiles list (e.g., 'gpu', 'cpu_heavy', 'cpu_light'). Only used in RunPod mode.",
      "title": "Runpod Compute Profile"
    },
    "implementation_pseudocode": {
      "description": "High-level pseudocode for the experiment implementation",
      "title": "Implementation Pseudocode",
      "type": "string"
    },
    "fallback_plan": {
      "description": "What to do if the primary approach fails - alternative methods, simplified versions",
      "title": "Fallback Plan",
      "type": "string"
    },
    "testing_plan": {
      "description": "How to validate the experiment works: start with small/fast tests, look for confirmation signals before running full-scale experiments",
      "title": "Testing Plan",
      "type": "string"
    }
  },
  "required": [
    "title",
    "implementation_pseudocode",
    "fallback_plan",
    "testing_plan"
  ],
  "title": "ExperimentPlan",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [2] HUMAN-USER prompt · 2026-06-26 00:30:01 UTC

```
Contrastive self-supervised pretraining for time-series anomaly detection
```

### [3] SKILL-INPUT — aii-web-tools · 2026-06-26 00:30:49 UTC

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
