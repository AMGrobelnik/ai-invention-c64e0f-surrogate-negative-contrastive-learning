# gen_plan_experiment_1 — test_idea

> Phase: `invention_loop` · round 2 · `gen_plan`
> Run: `run_ydNBgGRApc_8` — Time Anomaly Detection
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `gen_plan_experiment_1` (terminal_claude_agent, claude-haiku-4-5)

### [1] CONFIG · 2026-06-26 00:29:53 UTC

```
model: claude-haiku-4-5 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/gen_plan/gen_plan_experiment_1
```

### [2] SYSTEM-USER prompt · 2026-06-26 00:30:01 UTC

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

### [3] HUMAN-USER prompt · 2026-06-26 00:30:01 UTC

```
Contrastive self-supervised pretraining for time-series anomaly detection
```

### [4] ASSISTANT · 2026-06-26 00:30:49 UTC

```
Looking at this task, I need to create a detailed, actionable plan for implementing the Surrogate-Negative Contrastive Anomaly Learning (SN-CAL) experiment. Let me first research key technical details to make the plan concrete.
```

### [5] TOOL CALL — Skill · 2026-06-26 00:30:49 UTC

```
aii-web-tools
```

### [6] TOOL RESULT — Skill · 2026-06-26 00:30:49 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [7] TOOL CALL — Skill · 2026-06-26 00:30:49 UTC

```
aii-web-tools
```

### [8] TOOL RESULT — Skill · 2026-06-26 00:30:49 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [9] TOOL CALL — Skill · 2026-06-26 00:30:49 UTC

```
aii-web-tools
```

### [10] TOOL RESULT — Skill · 2026-06-26 00:30:49 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [11] TOOL CALL — ToolSearch · 2026-06-26 00:30:51 UTC

```
{'query': 'select:WebSearch,WebFetch', 'max_results': 5}
```

### [12] TOOL RESULT — ToolSearch · 2026-06-26 00:30:51 UTC

```
{"matches": ["WebSearch", "WebFetch"], "query": "select:WebSearch,WebFetch", "total_deferred_tools": 21}
```

### [13] TOOL CALL — WebSearch · 2026-06-26 00:30:57 UTC

```
IAAFT surrogate time series Python implementation
```

### [14] TOOL CALL — WebSearch · 2026-06-26 00:30:57 UTC

```
SMAP MSL SMD PSM time series anomaly detection benchmark datasets
```

### [15] TOOL CALL — WebSearch · 2026-06-26 00:30:57 UTC

```
InfoNCE contrastive learning PyTorch implementation time series
```

### [16] TOOL RESULT — WebSearch · 2026-06-26 00:31:03 UTC

```
{"query": "InfoNCE contrastive learning PyTorch implementation time series", "results": [{"tool_use_id": "srvtoolu_01WVX5qc4eZjHTcXXfyYHBhF", "content": [{"title": "GitHub - boschresearch/expclr: Official PyTorch implementation of the paper \"Utilizing Expert Features for Contrastive Learning of Time-Series Representations\"", "url": "https://github.com/boschresearch/expclr"}, {"title": "GitHub - RElbers/info-nce-pytorch: PyTorch implementation of the InfoNCE loss for self-supervised learning. · GitHub", "url": "https://github.com/RElbers/info-nce-pytorch"}, {"title": "info-nce-pytorch · PyPI", "url": "https://pypi.org/project/info-nce-pytorch/"}, {"title": "GitHub - arashkhoeini/infonce: Pytorch Implementation of InfoNCE Contrastive Loss · GitHub", "url": "https://github.com/arashkhoeini/infonce"}, {"title": "FreRA: A Frequency-Refined Augmentation for Contrastive Learning on Time Series Classification", "url": "https://arxiv.org/pdf/2505.23181"}, {"title": "GitHub - Duplums/yAwareContrastiveLearning: Official Pytorch Implementation for y-Aware Contrastive Learning · GitHub", "url": "https://github.com/Duplums/yAwareContrastiveLearning"}, {"title": "infonce · PyPI", "url": "https://pypi.org/project/infonce/"}, {"title": "Deep Learning for Time Series Classification and Extrinsic Regression: A   Current Survey", "url": "https://arxiv.org/pdf/2302.02515"}, {"title": "Time Series Change Point Detection with Self-Supervised Contrastive   Predictive Coding", "url": "https://arxiv.org/pdf/2011.14097"}, {"title": "Contrast All the Time: Learning Time Series Representation from Temporal Consistency", "url": "https://arxiv.org/pdf/2410.15416"}]}, "Based on the search results, here's what I found about InfoNCE contrastive learning PyTorch implementations for time series:\n\n## Key Resources\n\n**PyTorch Libraries:**\n- There is a PyTorch implementation of the InfoNCE loss from \"Representation Learning with Contrastive Predictive Coding\", available on GitHub (RElbers/info-nce-pytorch) and PyPI as the `info-nce-pytorch` package.\n- The package can be installed via: pip install info-nce-pytorch\n- Another option is the `infonce` package on PyPI, which is a Pytorch-based InfoNCE loss for self-supervised learning inspired by the original InfoNCE loss paper\n\n## How InfoNCE Works\n\nThe InfoNCE loss is commonly used in contrastive learning to maximize the similarity between positive pairs while minimizing it between negative pairs. In contrastive learning, the goal is to map high dimensional data to a lower dimensional embedding space where semantically similar samples are placed close together and semantically distinct samples are placed further apart.\n\n## Time Series Applications\n\nThe InfoNCE loss function is based on Noise Contrastive Estimation and has been adopted for representation learning techniques; it's designed to maximize the mutual information between consecutive time windows. Time-series methods like TS-TCC use weak and strong augmentations to transform input series into two views and then use a temporal contrasting module to learn robust temporal representations."], "durationSeconds": 6.712289600000004, "searchCount": 1}
```

### [17] TOOL RESULT — WebSearch · 2026-06-26 00:31:03 UTC

```
{"query": "IAAFT surrogate time series Python implementation", "results": [{"tool_use_id": "srvtoolu_019v5omzVrqzR39t1ALNYeG7", "content": [{"title": "GitHub - LeonardoRicci/iaaft: Matlab and Python functions for IAAFT surrogate generation.", "url": "https://github.com/LeonardoRicci/iaaft"}, {"title": "GitHub - mlcs/iaaft: Iterated Amplitude Adjusted Fast Fourier Transform time series surrogates", "url": "https://github.com/mlcs/iaaft"}, {"title": "iaaft/iaaft.py at main · mlcs/iaaft", "url": "https://github.com/mlcs/iaaft/blob/main/iaaft.py"}, {"title": "GitHub - manu-mannattil/nolitsa: A Python module implementing some standard algorithms used in nonlinear time series analysis", "url": "https://github.com/manu-mannattil/nolitsa"}, {"title": "Deciphering Dynamical Nonlinearities in Short Time Series Using   Recurrent Neural Networks", "url": "https://arxiv.org/pdf/1907.07181"}, {"title": "Using Surrogate Data to Detect Nonlinearity in Time Series - Sapien Labs | Shaping the Future of Mind Health", "url": "https://sapienlabs.org/using-surrogate-data-to-detect-nonlinearity-in-time-series/"}, {"title": "[2604.16257] MF-toolkit: A High-Performance Python Library for Multifractal Analysis with Automated Crossover Detection, Source Identification and Application to Gravitational Waves Data", "url": "https://arxiv.org/abs/2604.16257"}, {"title": "iaaft/generate_surrogate_iaaft.m at master · LeonardoRicci/iaaft", "url": "https://github.com/LeonardoRicci/iaaft/blob/master/generate_surrogate_iaaft.m"}, {"title": "MF-toolkit: A High-Performance Python Library for Multifractal Analysis with Automated Crossover Detection, Source Identification and Application to Gravitational Waves Data.", "url": "https://arxiv.org/html/2604.16257"}, {"title": "Amplitude adjusted Fourier (AAFT) · TimeseriesSurrogates.jl", "url": "https://juliadynamics.github.io/TimeseriesSurrogates.jl/v0.1/constrained/amplitude_adjusted.html"}]}, "Based on the search results, here are several Python implementations of IAAFT (Iterative Amplitude Adjusted Fourier Transform) surrogate time series:\n\n## Key Python Implementations\n\n**1. LeonardoRicci/iaaft** - This repository provides Matlab and Python functions implementing the IAAFT algorithm for generation of surrogate time series. The Python implementation requires Python 3.5 and NumPy 1.15 or later.\n\n**2. mlcs/iaaft** - This repo implements the iterative amplitude adjusted Fourier transform method to generate time series surrogates (randomised copies of a given time series) which preserve the power spectrum (and consequently the autocorrelation) of the original series. The algorithm is implemented as a Python module that requires numpy and tqdm (progress bar display).\n\n**3. NoLiTSA** - A Python module providing generation of FT, AAFT, and IAAFT surrogates from a scalar time series. NoLiTSA requires NumPy, SciPy, and Numba.\n\n**4. MF-toolkit** - A high-performance, parallelized Python library with a built-in implementation of the Iterative Amplitude Adjusted Fourier Transform (IAAFT) for generating surrogate data.\n\n## How IAAFT Works\n\nIAAFT generates a surrogate series preserving both the probability density function (amplitude distribution) and the power spectrum (linear correlations) of the original series by iteratively adjusting the amplitudes in the Fourier domain and the values in the time domain."], "durationSeconds": 7.314629694000003, "searchCount": 1}
```

### [18] TOOL RESULT — WebSearch · 2026-06-26 00:31:03 UTC

```
{"query": "SMAP MSL SMD PSM time series anomaly detection benchmark datasets", "results": [{"tool_use_id": "srvtoolu_01Da25ZCbV7bEvFsKtUDhU2D", "content": [{"title": "MSL & SMAP Datasets | thuml/Anomaly-Transformer | DeepWiki", "url": "https://deepwiki.com/thuml/Anomaly-Transformer/4.2-msl-and-smap-datasets"}, {"title": "Real-Time Proactive Anomaly Detection via Forward and Backward Forecast Modeling", "url": "https://arxiv.org/pdf/2602.11539"}, {"title": "TSLANet: Rethinking Transformers for Time Series Representation Learning", "url": "https://arxiv.org/pdf/2404.08472"}, {"title": "COMET: Codebook-based Online-adaptive Multi-scale Embedding for Time-series Anomaly Detection", "url": "https://arxiv.org/pdf/2602.01635"}, {"title": "Federated Learning with Reservoir State Analysis for Time Series Anomaly   Detection", "url": "https://arxiv.org/pdf/2502.05679"}, {"title": "Mamba Adaptive Anomaly Transformer with association discrepancy for time series", "url": "https://arxiv.org/pdf/2502.07858"}, {"title": "Time-Series Anomaly Detection with Implicit Neural Representation", "url": "https://arxiv.org/pdf/2201.11950"}, {"title": "DDMT: Denoising Diffusion Mask Transformer Models for Multivariate Time   Series Anomaly Detection", "url": "https://arxiv.org/pdf/2310.08800"}, {"title": "MTAD: Tools and Benchmarks for Multivariate Time Series Anomaly Detection", "url": "https://arxiv.org/pdf/2401.06175"}, {"title": "LEFT: Learnable Fusion of Tri-view Tokens for Unsupervised Time Series Anomaly Detection", "url": "https://arxiv.org/pdf/2602.08638"}]}, "Based on the search results, here's comprehensive information about these time series anomaly detection benchmark datasets:\n\n## Overview\n\nSMAP, MSL, SMD, and PSM are four benchmark datasets used for evaluating time series anomaly detection models.\n\n## Dataset Descriptions\n\n**SMAP (Soil Moisture Active Passive)**\nSMAP is released by NASA and contains labeled telemetry data from an Earth-observing satellite. It is a telemetry dataset collected from NASA's soil moisture observation satellite consisting of 25 variables with anomalous behaviors of spacecraft subsystems.\n\n**MSL (Mars Science Laboratory)**\nMSL is released by NASA and contains labeled telemetry data from the Curiosity Rover. It is a sensor and actuator dataset from NASA's Mars rover Curiosity consisting of 55 variables and serves as a benchmark for anomaly detection in space systems.\n\n**SMD (Server Machine Dataset)**\nSMD consists of metrics from 28 servers monitored over several months, capturing diverse failure modes such as CPU/memory overloads and service outages.\n\n**PSM (Pooled Server Metrics)**\nPSM is a dataset collected from internal server nodes at eBay, consisting of 25 server monitoring metrics such as CPU utilization, memory usage, and network traffic. It provides sensor readings from power grid substations, with anomalies due to maintenance, power surges, and grid faults.\n\n## Dataset Statistics\n\nThe datasets have varying sizes and anomaly ratios: MSL has 46,655 training and 85,391 test samples with 10.5% anomalies; SMAP has 108,148 training and 454,652 test samples with 12.8% anomalies; SMD has 566,725 training and 850,100 test samples with 4.16% anomalies; PSM has 103,289 training and 114,336 test samples with 27.76% anomalies."], "durationSeconds": 7.892079655999995, "searchCount": 1}
```

### [19] ASSISTANT · 2026-06-26 00:31:09 UTC

```
Now let me fetch more details on specific implementations and baselines:
```

### [20] TOOL CALL — WebFetch · 2026-06-26 00:31:09 UTC

```
URL: https://github.com/mlcs/iaaft
Prompt: What is the API and usage pattern for IAAFT surrogate generation in Python?
```

### [21] TOOL CALL — WebSearch · 2026-06-26 00:31:09 UTC

```
Anomaly Transformer TranAD DCDetector LSTM-AE time series anomaly detection baselines 2023 2024
```

### [22] TOOL CALL — WebSearch · 2026-06-26 00:31:09 UTC

```
BDS test correlation dimension time series nonlinearity Python
```

### [23] TOOL RESULT — WebFetch · 2026-06-26 00:31:11 UTC

```
{"bytes": 267548, "code": 200, "codeText": "OK", "result": "# IAAFT Surrogate Generation API\n\nBased on the repository documentation, the usage pattern is straightforward:\n\n**Installation:**\nDownload the `iaaft.py` module directly into your project and import it with `import iaaft`.\n\n**API Usage:**\nCall the main function with `iaaft.surrogates()` and pass appropriate arguments. The exact parameter specifications aren't detailed in the available content, but the function generates randomized time series copies that preserve the power spectrum and autocorrelation of the original data.\n\n**Dependencies:**\n- numpy\n- tqdm (for progress bars)\n\n**Example Performance:**\nAccording to the repository, generating 1000 surrogates from an autoregressive time series takes approximately 35 seconds on an Intel Core i9-9880H processor.\n\nThe implementation is based on the iterative amplitude adjusted Fourier transform methodology described in Venema, Ament & Simmer (2006), which \"preserve[s] the power spectrum (and consequently the autocorrelation) of the original series.\"\n\nFor detailed parameter documentation, you would need to examine the `iaaft.py` source file or the `example.py` demonstration script directly.", "durationMs": 4605, "url": "https://github.com/mlcs/iaaft"}
```

### [24] TOOL RESULT — WebSearch · 2026-06-26 00:31:16 UTC

```
{"query": "BDS test correlation dimension time series nonlinearity Python", "results": [{"tool_use_id": "srvtoolu_01PyksNUE1ARnjB8MN8EKPjx", "content": [{"title": "BDS Test for Nonlinearity Calculator | MetricGate", "url": "https://metricgate.com/docs/brock-dechert-scheinkman-test/"}, {"title": "Evidence of chaos and nonlinear dynamics in the Peruvian financial   market", "url": "https://arxiv.org/pdf/1512.05445"}, {"title": "Using BDS statistics to detect nonlinearity in time series ∑", "url": "https://2001.isiproceedings.org/pdf/98.PDF"}, {"title": "A nonlinearity and model speciﬁcation test for functional time series Xin Huang", "url": "https://arxiv.org/pdf/2304.01558"}, {"title": "Regime Discovery and Intra-Regime Return Dynamics in Global Equity Markets", "url": "https://arxiv.org/pdf/2601.08571"}, {"title": "(PDF) Detection of Non-Linearity in the Time Series Using BDS Test", "url": "https://www.researchgate.net/publication/284206488_Detection_of_Non-Linearity_in_the_Time_Series_Using_BDS_Test"}, {"title": "Detection of Non-Linearity in the Time Series Using BDS Test :: Science Publishing Group", "url": "https://article.sciencepublishinggroup.com/html/10.11648.j.sjams.20150304.13.html"}, {"title": "A Mutual Information Approach to Calculating Nonlinearity", "url": "https://arxiv.org/pdf/1512.00750"}]}, "I've completed the web search for \"BDS test correlation dimension time series nonlinearity Python\". Here are the key findings:\n\n## Overview of BDS Test\n\nThe BDS test, developed by Brock, Dechert and Scheinkman, is based on the correlation dimension to detect nonlinear structure in a time series. It is a non-parametric method of testing for non-linear patterns in time series with origins in deterministic nonlinear dynamics and chaos theory.\n\n## How It Works\n\nThe null hypothesis is that data in a time series is independently and identically distributed (iid). The method of delays embeds a scalar time series into an m-dimensional space, and the correlation integral measures the fractal dimension of deterministic data, i.e., the frequency with which temporal patterns are repeated in the data.\n\n## Key Characteristics\n\nThe BDS test is likely the most widely used test for nonlinearity currently. By testing the full correlation integral structure across multiple embedding dimensions, it catches nonlinear dependence, heteroscedasticity, and chaos that standard tests leave undetected.\n\n## Parameters\n\nCommon values for embedding dimension (m) are 2 to 6, with results at multiple dimensions strengthening inference. Epsilon (ε) is the distance threshold used to count nearby pairs in the embedding space, typically set to 0.5 to 2 times the standard deviation of the series, where smaller ε focuses on finer structure and larger ε captures coarser dependence.\n\nThe search results provide theoretical and practical information about the BDS test, though specific Python implementation details were not prominently featured in these results."], "durationSeconds": 7.225624016999995, "searchCount": 1}
```

### [25] TOOL RESULT — WebSearch · 2026-06-26 00:31:16 UTC

```
{"query": "Anomaly Transformer TranAD DCDetector LSTM-AE time series anomaly detection baselines 2023 2024", "results": [{"tool_use_id": "srvtoolu_01CEJweEvUfN5T2EZf49M8AS", "content": [{"title": "Transformer-based anomaly detection for satellite telemetry data - ScienceDirect", "url": "https://www.sciencedirect.com/science/article/pii/S0094576525006095"}, {"title": "TranAD: deep transformer networks for anomaly detection in multivariate time series data | Request PDF", "url": "https://www.researchgate.net/publication/361482222_TranAD_deep_transformer_networks_for_anomaly_detection_in_multivariate_time_series_data"}, {"title": "Decomposition-based multi-scale transformer framework for time series   anomaly detection", "url": "https://arxiv.org/pdf/2504.14206"}, {"title": "Anomaly Detection Method for Time Series Data Based on Transformer Reconstruction", "url": "https://dl.acm.org/doi/fullHtml/10.1145/3594692.3594702"}, {"title": "STAR: Boosting Time Series Foundation Models for Anomaly Detection through State-aware Adapter", "url": "https://arxiv.org/pdf/2510.16014"}, {"title": "TranAD: deep transformer networks for anomaly detection in multivariate time series data: Proceedings of the VLDB Endowment: Vol 15, No 6", "url": "https://dl.acm.org/doi/abs/10.14778/3514061.3514067"}, {"title": "SimAD: A Simple Dissimilarity-based Approach for Time Series Anomaly Detection", "url": "https://arxiv.org/pdf/2405.11238"}, {"title": "[2201.07284] TranAD: Deep Transformer Networks for Anomaly Detection in Multivariate Time Series Data", "url": "https://arxiv.org/abs/2201.07284"}, {"title": "Pi-transformer: A prior-informed dual-attention model for multivariate time-series anomaly detection", "url": "https://arxiv.org/pdf/2509.19985"}]}, "I've found comprehensive information about these time series anomaly detection methods. Here's what the search results reveal:\n\n## Key Methods\n\n**TranAD**: TranAD is a deep encoder–decoder transformer structure designed in 2022 by Tuli et al. to detect and diagnose anomalies in time series data using a GAN-style adversarial training approach. TranAD architecture leverages a two-phase adversarial training process to extract both temporal context information and small deviation of anomaly.\n\n**Anomaly Transformer**: Anomaly Transformer (Xu et al. 2022) distinguishes anomalies by modeling the discrepancy between prior-association and series-association.\n\n**DCdetector**: DCdetector (Yang et al. 2023) utilizes a dual-attention structure to perform forward contrastive learning on representations of multi-scale time-series slices.\n\n## Baseline Methods\n\nThe search results reference additional important baselines including LSTM-NDT (Hundman et al. 2018), OmniAnomaly (Su et al. 2019), and MSCRED (Zhang et al. 2019) which model normal behavioural patterns and identify deviations by quantifying reconstruction errors.\n\n## Performance\n\nTranAD outperforms state-of-the-art baseline methods in detection and diagnosis performance, increasing F1 scores by up to 17% and reducing training times by up to 99% compared to the baselines.\n\nThese methods represent the key contrastive learning and transformer-based approaches that have dominated time series anomaly detection benchmarks in 2023-2024."], "durationSeconds": 8.489238314000001, "searchCount": 1}
```

### [26] ASSISTANT · 2026-06-26 00:32:14 UTC

```
Perfect. Now I have sufficient technical depth. Let me create a comprehensive, actionable plan for the executor.
```

### [27] TOOL CALL — Write · 2026-06-26 00:32:14 UTC

```
File: /ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/gen_plan/gen_plan_experiment_1/.terminal_claude_agent_struct_out.json

{
  "title": "SN-CAL: IAAFT Surrogate Contrastive Anomaly Learning",
  "summary": "Implement complete pipeline for surrogate-negative contrastive pretraining on time-series anomaly detection. Train 3-5 independent seeds with InfoNCE loss on SMAP/MSL/SMD/PSM benchmarks. Report raw F1 (primary), AUC-ROC, AUC-PR with proper multi-seed statistics. Validate phase-coherence prerequisite and ablate surrogate type/count/gap with monotonicity verification.",
  "runpod_compute_profile": "gpu",
  "implementation_pseudocode": "# PHASE 1: DATA LOADING & PHASE-COHERENCE PREREQUISITE VALIDATION\n1. Load SMAP, MSL, SMD, PSM from datasets (HuggingFace or local cache)\n2. For each dataset, extract labeled normal and anomalous windows (window_len=120)\n3. Compute nonlinearity statistics on both cohorts:\n   - BDS test (embedding dim 2-5, eps=0.5-2σ) → null=iid, reject=nonlinear\n   - Report: % anomalies with measurable phase-coherence reduction vs. normal\n   - Prerequisite PASS if ≥50% of anomaly classes show reduced nonlinearity\n   - Log results to metrics_prerequisites.json with p-values and effect sizes\n4. If prerequisite fails on a dataset, flag and document; proceed with other datasets\n\n# PHASE 2: SURROGATE GENERATION & VALIDATION\n1. Integrate IAAFT implementation (use mlcs/iaaft or Leonardo Ricci IAAFT from GitHub)\n2. For each training window W of length 120:\n   - Generate IAAFT surrogate S(W): iterate 10-50 rounds until amplitude convergence\n   - Validate surrogate properties:\n     * Power spectrum preserved (cosine_similarity(fft(W), fft(S(W))) > 0.95)\n     * Value distribution preserved (KS test p > 0.05)\n     * Temporal structure destroyed (autocorr at lag-1: |corr(W)| >> |corr(S(W))|)\n   - Time: O(L log L) per window (L=120); parallelize batch of 32\n   - Cache surrogates to disk (train_surrogates/) to avoid recomputation\n3. Compute and log surrogate quality metrics (spec_similarity, dist_ks_pval, ac_ratio)\n4. Ablation group 1a: Generate AAFT (non-iterative) surrogates for comparison\n5. Ablation group 1b: Generate random-phase Fourier surrogates (destroy both phase & amplitude)\n\n# PHASE 3: ENCODER ARCHITECTURE & CONTRASTIVE PRETRAINING\n1. Architecture: 1D CNN with residual blocks\n   - Input: (batch, 1, 120) for univariate channels\n   - Block 1: Conv1D(1→32, kernel=5, stride=1) + ReLU + BatchNorm\n   - Block 2: Conv1D(32→64, kernel=5, stride=2) + ReLU + BatchNorm + residual\n   - Block 3: Conv1D(64→128, kernel=3, stride=2) + ReLU + BatchNorm + residual\n   - Block 4: Conv1D(128→256, kernel=3, stride=1) + ReLU + BatchNorm + residual\n   - GlobalAvgPool → Dense(256→128) → L2-normalize\n   - Total params: ~80k (lightweight, train in <6h on GPU)\n2. Contrastive loss: InfoNCE with temperature τ=0.07\n   - Positive pairs: (W_t, W_{t+gap}) for gap∈{1,2,5} (ablation)\n   - Negative pairs per anchor W_t:\n     * S(W_t): IAAFT surrogate (load-bearing negative)\n     * {W_j : j ∉ [t-10, t+10]}: temporal negatives from rest of batch\n     * Total negatives per anchor: 1 + (bsz - 1) - surrounding_window_size\n   - Loss: log(exp(sim(E(W_t),E(W_t+gap))/τ) / Σ exp(sim(E(W_t),E(neg))/τ))\n3. Training loop (5 independent seeds):\n   - Seed s ∈ {0,1,2,3,4}: set torch.manual_seed(s), np.random_seed(s)\n   - Optimizer: Adam, lr=1e-3, bsz=128, epochs=50-100\n   - LR scheduler: ReduceLROnPlateau(factor=0.5, patience=5) if loss plateaus\n   - Early stop: if val_loss does not improve for 10 epochs, stop\n   - Log: train_loss, val_loss per epoch to losses_seed_{s}.csv\n4. Ablation group 2: Compare negatives\n   - 2a: IAAFT only (1 surrogate)\n   - 2b: AAFT only (1 surrogate)\n   - 2c: Random-phase Fourier only\n   - 2d: Multi-IAAFT (3 independent surrogates per anchor)\n   - 2e: Multi-IAAFT (5 independent surrogates)\n   - Report loss curves and embedding distribution stats (mean, std, dispersion)\n5. Ablation group 3: Positive pair gaps\n   - 3a: gap=1 (adjacent windows)\n   - 3b: gap=2\n   - 3c: gap=5\n   - Report final AUC-ROC for each gap on validation set\n\n# PHASE 4: ANOMALY SCORING & INFERENCE\n1. Anomaly scoring variant (a): Linearization score (PRIMARY)\n   - For each test window W_test: S(W_test) ← generate IAAFT surrogate\n   - score_lin(W_test) = cosine_similarity(E(W_test), E(S(W_test)))\n   - High score → window similar to linear baseline → anomaly\n   - Threshold τ: select from validation set (maximize F1 on val)\n2. Anomaly scoring variant (b): k-NN distance (SECONDARY)\n   - Embed all training normal windows → embedding space\n   - For test window W_test, compute distance to k=5 nearest normal neighbors\n   - score_knn(W_test) = mean_distance to k-NN\n   - High distance → far from normal region → anomaly\n   - Threshold τ: select from validation set\n3. Report both variants separately in results table (required by spec)\n\n# PHASE 5: EVALUATION ON BENCHMARKS\n1. For each dataset (SMAP, MSL, SMD, PSM) and each seed s:\n   a. Load pretrained encoder from seed s\n   b. Extract embeddings for test set windows\n   c. Generate surrogates for test set (can parallelize)\n   d. Compute scores: linearization_score (W_test), knn_distance (W_test)\n   e. Evaluate both scoring variants:\n      - For each variant, sweep threshold on validation set\n      - Compute: raw F1, AUC-ROC, AUC-PR on test set\n      - Report metrics to results_seed_{s}_dataset_{d}_variant_{v}.json\n   f. Point-biserial correlation: corr(linearization_score, is_anomaly_label)\n      - Return: r, p-value, 95% CI\n      - Report to correlations_seed_{s}_dataset_{d}.json\n2. Compute aggregates across seeds:\n   - For each metric: mean_seed ± std_seed, 95% CI (normal approximation)\n   - Create summary table: datasets × variants, rows=metrics, cells=mean±std\n3. Ablation result aggregation:\n   - Group 1 (surrogate type): compare AUC-ROC across IAAFT/AAFT/random-phase\n   - Group 2 (surrogate count): plot AUC-ROC vs. count (1,3,5); inspect for monotonicity\n   - Group 3 (gap): plot AUC-ROC vs. gap; note optimal gap\n   - Log all ablation curves to ablation_results.json\n\n# PHASE 6: BASELINE COMPARISONS\n1. Implement or load baseline methods:\n   - LSTM-AE: 2-layer LSTM encoder→decoder, MSE reconstruction loss (Malhotra et al. 2015)\n   - Anomaly Transformer: multi-head association learning (Xu et al. 2022, ICLR)\n   - TranAD: transformer encoder-decoder with adversarial training (VLDB 2022)\n   - DCDetector: dual-attention contrastive learning (KDD 2023)\n2. Train each baseline on same train/val split as SN-CAL (3 seeds each)\n3. Evaluate on same test sets with same metrics (raw F1, AUC-ROC, AUC-PR)\n4. Report: baseline_results_seed_{s}.json per baseline\n5. Comparison table: SN-CAL vs. all baselines, metrics×datasets\n\n# PHASE 7: REPRODUCIBILITY & OUTPUT\n1. Log system info:\n   - GPU model, CUDA version, torch version\n   - CPU count, RAM, disk space\n   - Python version, package versions (numpy, scipy, sklearn)\n2. Create reproducibility checklist:\n   - Code repository hash (git commit)\n   - Random seed log (all 5 seeds used)\n   - Hardware specs (as above)\n   - Data versions (SMAP/MSL/SMD/PSM source URLs or hashes)\n3. Package method_out.json with structure:\n   {\n     \"experiment\": \"SN-CAL Phase 2\",\n     \"hypothesis\": \"Surrogate-negative contrastive learning captures nonlinear temporal structure\",\n     \"date\": \"YYYY-MM-DD\",\n     \"prerequisites\": {\n       \"smap\": {\"bds_test_pval\": [...], \"pct_anomalies_nonlinear\": 0.XX, \"status\": \"PASS/FAIL\"},\n       \"msl\": {...}, \"smd\": {...}, \"psm\": {...}\n     },\n     \"surrogate_quality\": {\n       \"spec_similarity_mean\": 0.97,\n       \"ac_ratio_mean\": 3.5,\n       \"cached_surrogates_count\": 45000\n     },\n     \"results\": {\n       \"linearization_variant\": {\n         \"smap\": {\"f1_mean\": 0.XX, \"f1_std\": 0.XX, \"auc_roc_mean\": 0.XX, ...},\n         \"msl\": {...}, \"smd\": {...}, \"psm\": {...}\n       },\n       \"knn_variant\": {...}\n     },\n     \"correlations\": {\n       \"smap\": {\"r\": 0.XX, \"p\": 0.XX, \"ci_95\": [0.XX, 0.XX]},\n       \"msl\": {...}, \"smd\": {...}, \"psm\": {...}\n     },\n     \"ablations\": {\n       \"surrogate_type\": {\"iaaft_auc\": 0.XX, \"aaft_auc\": 0.XX, ...},\n       \"surrogate_count\": {\"count_1_auc\": 0.XX, \"count_3_auc\": 0.XX, \"count_5_auc\": 0.XX, \"monotonic\": true/false},\n       \"positive_gap\": {\"gap_1_auc\": 0.XX, \"gap_2_auc\": 0.XX, \"gap_5_auc\": 0.XX}\n     },\n     \"baseline_comparison\": {\n       \"smap\": {\"sn_cal_f1\": 0.XX, \"lstm_ae_f1\": 0.XX, \"anomaly_transformer_f1\": 0.XX, ...},\n       \"msl\": {...}, \"smd\": {...}, \"psm\": {...}\n     },\n     \"reproducibility\": {\n       \"git_commit\": \"abc123def456\",\n       \"seeds_used\": [0, 1, 2, 3, 4],\n       \"gpu\": \"NVIDIA RTX A4500, 20GB VRAM\",\n       \"torch_version\": \"2.1.0\",\n       \"cuda_version\": \"12.1\",\n       \"python_version\": \"3.12\",\n       \"training_time_hours\": XX.X\n     }\n   }\n4. Final deliverables:\n   - method_out.json (above structure)\n   - results/ directory with all per-seed, per-dataset JSON files\n   - losses/ directory with training curves (losses_seed_{s}.csv)\n   - ablations/ directory with loss curves and embedding plots\n   - surrogates/ directory (cached IAAFT surrogates for reuse)\n   - baselines/ directory with baseline results",
  "fallback_plan": "FALLBACK SCENARIOS:\n\n1. IAAFT CONVERGENCE TIMEOUT\n   - If IAAFT surrogate iteration exceeds 50 rounds or 5 minutes per window:\n   - Switch to AAFT (non-iterative, O(L log L)) for that window batch\n   - Log timeout count to metrics.json; flag datasets with high timeout rate\n   - Continue experiment with partial surrogate pool (document in output)\n\n2. PREREQUISITE VALIDATION FAILS (< 50% ANOMALIES SHOW PHASE COHERENCE REDUCTION)\n   - Proceed with encoder training anyway on all datasets (don't abort)\n   - Flag dataset as \"conditional\" in results\n   - Report AUC for datasets that pass prerequisite separately from those that fail\n   - Interpret as evidence that the hypothesis holds for some anomaly types but not others\n   - This is still informative and publishable (partial confirmation)\n\n3. CONTRASTIVE PRETRAINING LOSS DOES NOT CONVERGE\n   - If loss plateaus before 20 epochs or diverges:\n   - Reduce learning rate by 2x or switch to SGD with momentum=0.9\n   - Increase batch normalization momentum from 0.1 to 0.3\n   - If still diverges: reduce batch size to 64 (more gradient signal per step)\n   - Log all optimizer changes to training_log.json\n\n4. EMBEDDING SPACE IS DEGENERATE (HIGH COLLAPSE)\n   - If cosine_similarity(E(W1), E(W2)) ≈ 1.0 for all W_i (mode collapse):\n   - Add L2 regularization on embeddings: loss += 0.01 * ||E(W)||^2\n   - Reduce temperature τ from 0.07 to 0.05 (sharper negative ranking)\n   - Increase number of hard negatives per batch (more temporal negatives)\n\n5. MEMORY OOM DURING SURROGATE GENERATION\n   - If batch_size=32 for surrogate FFT exceeds GPU RAM:\n   - Reduce to batch_size=16 or batch_size=8\n   - Generate surrogates on CPU in parallel (multiprocessing.Pool) instead\n   - Cache to disk immediately after generation\n\n6. BASELINE IMPLEMENTATIONS UNAVAILABLE\n   - If TranAD or DCDetector repos are not accessible:\n   - Use simplified baseline: standard LSTM-AE + reconstruction-threshold\n   - Or implement Anomaly Transformer from arXiv paper (Xu et al. 2022) from scratch\n   - Report which baselines were replaced and with what simplification\n\n7. MULTI-SEED TRAINING TIMEOUT\n   - If 5 seeds cannot complete in 6h on single GPU:\n   - Reduce epochs from 100 to 50 (early stop should catch this)\n   - Run seeds 0,1,2 in 6h; report results with n=3 seeds instead of 5\n   - Document wall-clock time per seed; extrapolate if possible\n\n8. BENCHMARK DATASET LOAD FAILURE\n   - If HuggingFace dataset load fails (network error):\n   - Check for local cache at ~/.cache/huggingface/datasets/\n   - Download manually from NASA/eBay repos (URLs in hypothesis)\n   - If unavailable: use synthetic ARIMA time series with injected anomalies (scikit-learn)\n   - Document dataset substitution in method_out.json\n\nALL FALLBACK ACTIONS MUST BE LOGGED AND REPORTED IN method_out.json UNDER \"execution_notes\". DO NOT SILENTLY SUBSTITUTE OR SKIP COMPONENTS.",
  "testing_plan": "TESTING PROGRESSION (Mini → Full):\n\n## UNIT TESTS (5 min):\n1. Test IAAFT surrogate generation:\n   - Generate surrogate for 1 window (len=120) from random series\n   - Verify: output shape=(120,), dtype=float\n   - Verify: power spectrum cosine_sim > 0.90\n   - Verify: value distribution KS test p > 0.05\n2. Test encoder forward pass:\n   - Create random batch (bsz=4, channels=1, len=120)\n   - Pass through encoder\n   - Verify: output shape=(4, 128), ||output||=1 (normalized)\n3. Test InfoNCE loss computation:\n   - Create embeddings (bsz=4, dim=128)\n   - Create 1 positive pair + 3 random negatives\n   - Compute InfoNCE loss\n   - Verify: loss is scalar, loss > 0, loss < 100 (not diverged)\n4. Test data loader:\n   - Load one batch from SMAP dataset\n   - Verify: windows shape=(bsz, channels, len)\n   - Verify: labels shape=(bsz,), dtype=int\n   - Verify: no NaN/Inf values\n\n## MINI TEST (30 min):\n1. Prerequisite validation on SMAP only:\n   - Sample 500 normal + 500 anomalous windows\n   - Compute BDS test on subset (embedding dim 2,3)\n   - Report: % anomalies with reduced nonlinearity\n   - Decision: PASS/FAIL (if FAIL, document and continue)\n2. Surrogate generation on mini train set (100 windows):\n   - Generate IAAFT surrogates\n   - Verify: surrogate quality metrics (spec_sim, ac_ratio) match expectations\n   - Time: should complete in <1 min for 100 windows\n3. Train contrastive encoder for 3 epochs on SMAP train set:\n   - Batch size=32, window_len=120\n   - Verify: loss decreases over 3 epochs (≥10% drop)\n   - Verify: embeddings become more separated (cosine_sim spread increases)\n   - Log: loss_epoch0, loss_epoch1, loss_epoch2\n4. Anomaly scoring on 100 test windows:\n   - Compute linearization_score and knn_distance for each\n   - Verify: scores in reasonable range (cosine [-1,1], distance [0, ∞))\n   - Compute correlation with labels: r > 0 if hypothesis holds\n   - Report: mean_score(normal), mean_score(anomaly); should differ\n5. Validation F1:\n   - Sweep threshold on 100 validation windows\n   - Report: max F1 achieved, threshold value\n   - Decision: if F1 > 0.5, hypothesis shows promise; continue to full run\n\n## FULL TEST (6h):\n1. Phase 1: Prerequisite validation on ALL datasets (SMAP, MSL, SMD, PSM)\n   - BDS test with full embedding dimensions (2-5)\n   - Report: pct_anomalies_nonlinear per dataset\n   - Decision: PASS (≥50%) or FLAG (< 50%) per dataset\n2. Phase 2: Surrogate generation for all train windows\n   - IAAFT surrogates cached to disk\n   - Parallelize across available CPU cores (multiprocessing)\n   - Time check: should complete in <1h for 100k+ windows\n3. Phase 3: Train 5 independent encoder seeds\n   - Run seeds 0-4 sequentially or in parallel if multi-GPU\n   - Per seed: 50-100 epochs on full train set\n   - Log: final loss per seed; should be similar (within 10%)\n   - Verify: loss curves show convergence (no divergence)\n4. Phase 4: Anomaly scoring on all test sets\n   - Generate surrogates for test windows (cached if possible)\n   - Compute both scoring variants (linearization + knn)\n   - Time check: should complete in <1h\n5. Phase 5: Evaluation metrics\n   - Compute raw F1, AUC-ROC, AUC-PR for both variants\n   - Compute point-biserial correlation (linearization score vs. labels)\n   - Report: mean ± std across 5 seeds, 95% CI\n   - Decision: AUC-ROC ≥ 0.80 on ≥2 datasets? Outperform random-negative baseline by ≥2 AUC points?\n6. Phase 6: Ablations (verify monotonicity)\n   - Surrogate type: IAAFT vs. AAFT vs. random-phase\n   - Surrogate count: 1 vs. 3 vs. 5 (plot to inspect monotonicity)\n   - Positive gap: 1 vs. 2 vs. 5\n   - Report: AUC-ROC per ablation condition; flag if non-monotonic\n7. Phase 7: Baseline comparisons\n   - LSTM-AE, Anomaly Transformer, TranAD, DCDetector (3 seeds each)\n   - Report: F1, AUC-ROC, AUC-PR per baseline\n   - Comparison table: SN-CAL vs. baselines\n8. Phase 8: Output assembly\n   - Write method_out.json with all results, ablations, reproducibility info\n   - Verify JSON schema (no missing fields, valid numbers)\n   - Verify: all results directories exist and contain expected files\n\nCRITICAL DECISION GATES:\n- After mini test: if loss doesn't decrease or F1 < 0.5, abort and debug encoder/loss\n- After prerequisite validation: if < 50% anomalies show nonlinearity reduction on ALL datasets, flag as negative result but continue (informative failure)\n- After full training: if AUC-ROC < 0.70 on all datasets, investigate whether contrastive signal is working (embedding visualization, loss curves)\n- After ablations: if surrogate_count results are non-monotonic, inspect embedding distributions and loss curves to explain why (not a failure, but requires investigation)"
}
```

### [28] TOOL RESULT — Write · 2026-06-26 00:32:14 UTC

```
{"type": "create", "filePath": "/ai-inventor/aii_data/runs/run_ydNBgGRApc_8/3_invention_loop/iter_2/gen_plan/gen_plan_experiment_1/.terminal_claude_agent_struct_out.json", "content": "{\n  \"title\": \"SN-CAL: IAAFT Surrogate Contrastive Anomaly Learning\",\n  \"summary\": \"Implement complete pipeline for surrogate-negative contrastive pretraining on time-series anomaly detection. Train 3-5 independent seeds with InfoNCE loss on SMAP/MSL/SMD/PSM benchmarks. Report raw F1 (primary), AUC-ROC, AUC-PR with proper multi-seed statistics. Validate phase-coherence prerequisite and ablate surrogate type/count/gap with monotonicity verification.\",\n  \"runpod_compute_profile\": \"gpu\",\n  \"implementation_pseudocode\": \"# PHASE 1: DATA LOADING & PHASE-COHERENCE PREREQUISITE VALIDATION\\n1. Load SMAP, MSL, SMD, PSM from datasets (HuggingFace or local cache)\\n2. For each dataset, extract labeled normal and anomalous windows (window_len=120)\\n3. Compute nonlinearity statistics on both cohorts:\\n   - BDS test (embedding dim 2-5, eps=0.5-2σ) → null=iid, reject=nonlinear\\n   - Report: % anomalies with measurable phase-coherence reduction vs. normal\\n   - Prerequisite PASS if ≥50% of anomaly classes show reduced nonlinearity\\n   - Log results to metrics_prerequisites.json with p-values and effect sizes\\n4. If prerequisite fails on a dataset, flag and document; proceed with other datasets\\n\\n# PHASE 2: SURROGATE GENERATION & VALIDATION\\n1. Integrate IAAFT implementation (use mlcs/iaaft or Leonardo Ricci IAAFT from GitHub)\\n2. For each training window W of length 120:\\n   - Generate IAAFT surrogate S(W): iterate 10-50 rounds until amplitude convergence\\n   - Validate surrogate properties:\\n     * Power spectrum preserved (cosine_similarity(fft(W), fft(S(W))) > 0.95)\\n     * Value distribution preserved (KS test p > 0.05)\\n     * Temporal structure destroyed (autocorr at lag-1: |corr(W)| >> |corr(S(W))|)\\n   - Time: O(L log L) per window (L=120); parallelize batch of 32\\n   - Cache surrogates to disk (train_surrogates/) to avoid recomputation\\n3. Compute and log surrogate quality metrics (spec_similarity, dist_ks_pval, ac_ratio)\\n4. Ablation group 1a: Generate AAFT (non-iterative) surrogates for comparison\\n5. Ablation group 1b: Generate random-phase Fourier surrogates (destroy both phase & amplitude)\\n\\n# PHASE 3: ENCODER ARCHITECTURE & CONTRASTIVE PRETRAINING\\n1. Architecture: 1D CNN with residual blocks\\n   - Input: (batch, 1, 120) for univariate channels\\n   - Block 1: Conv1D(1→32, kernel=5, stride=1) + ReLU + BatchNorm\\n   - Block 2: Conv1D(32→64, kernel=5, stride=2) + ReLU + BatchNorm + residual\\n   - Block 3: Conv1D(64→128, kernel=3, stride=2) + ReLU + BatchNorm + residual\\n   - Block 4: Conv1D(128→256, kernel=3, stride=1) + ReLU + BatchNorm + residual\\n   - GlobalAvgPool → Dense(256→128) → L2-normalize\\n   - Total params: ~80k (lightweight, train in <6h on GPU)\\n2. Contrastive loss: InfoNCE with temperature τ=0.07\\n   - Positive pairs: (W_t, W_{t+gap}) for gap∈{1,2,5} (ablation)\\n   - Negative pairs per anchor W_t:\\n     * S(W_t): IAAFT surrogate (load-bearing negative)\\n     * {W_j : j ∉ [t-10, t+10]}: temporal negatives from rest of batch\\n     * Total negatives per anchor: 1 + (bsz - 1) - surrounding_window_size\\n   - Loss: log(exp(sim(E(W_t),E(W_t+gap))/τ) / Σ exp(sim(E(W_t),E(neg))/τ))\\n3. Training loop (5 independent seeds):\\n   - Seed s ∈ {0,1,2,3,4}: set torch.manual_seed(s), np.random_seed(s)\\n   - Optimizer: Adam, lr=1e-3, bsz=128, epochs=50-100\\n   - LR scheduler: ReduceLROnPlateau(factor=0.5, patience=5) if loss plateaus\\n   - Early stop: if val_loss does not improve for 10 epochs, stop\\n   - Log: train_loss, val_loss per epoch to losses_seed_{s}.csv\\n4. Ablation group 2: Compare negatives\\n   - 2a: IAAFT only (1 surrogate)\\n   - 2b: AAFT only (1 surrogate)\\n   - 2c: Random-phase Fourier only\\n   - 2d: Multi-IAAFT (3 independent surrogates per anchor)\\n   - 2e: Multi-IAAFT (5 independent surrogates)\\n   - Report loss curves and embedding distribution stats (mean, std, dispersion)\\n5. Ablation group 3: Positive pair gaps\\n   - 3a: gap=1 (adjacent windows)\\n   - 3b: gap=2\\n   - 3c: gap=5\\n   - Report final AUC-ROC for each gap on validation set\\n\\n# PHASE 4: ANOMALY SCORING & INFERENCE\\n1. Anomaly scoring variant (a): Linearization score (PRIMARY)\\n   - For each test window W_test: S(W_test) ← generate IAAFT surrogate\\n   - score_lin(W_test) = cosine_similarity(E(W_test), E(S(W_test)))\\n   - High score → window similar to linear baseline → anomaly\\n   - Threshold τ: select from validation set (maximize F1 on val)\\n2. Anomaly scoring variant (b): k-NN distance (SECONDARY)\\n   - Embed all training normal windows → embedding space\\n   - For test window W_test, compute distance to k=5 nearest normal neighbors\\n   - score_knn(W_test) = mean_distance to k-NN\\n   - High distance → far from normal region → anomaly\\n   - Threshold τ: select from validation set\\n3. Report both variants separately in results table (required by spec)\\n\\n# PHASE 5: EVALUATION ON BENCHMARKS\\n1. For each dataset (SMAP, MSL, SMD, PSM) and each seed s:\\n   a. Load pretrained encoder from seed s\\n   b. Extract embeddings for test set windows\\n   c. Generate surrogates for test set (can parallelize)\\n   d. Compute scores: linearization_score (W_test), knn_distance (W_test)\\n   e. Evaluate both scoring variants:\\n      - For each variant, sweep threshold on validation set\\n      - Compute: raw F1, AUC-ROC, AUC-PR on test set\\n      - Report metrics to results_seed_{s}_dataset_{d}_variant_{v}.json\\n   f. Point-biserial correlation: corr(linearization_score, is_anomaly_label)\\n      - Return: r, p-value, 95% CI\\n      - Report to correlations_seed_{s}_dataset_{d}.json\\n2. Compute aggregates across seeds:\\n   - For each metric: mean_seed ± std_seed, 95% CI (normal approximation)\\n   - Create summary table: datasets × variants, rows=metrics, cells=mean±std\\n3. Ablation result aggregation:\\n   - Group 1 (surrogate type): compare AUC-ROC across IAAFT/AAFT/random-phase\\n   - Group 2 (surrogate count): plot AUC-ROC vs. count (1,3,5); inspect for monotonicity\\n   - Group 3 (gap): plot AUC-ROC vs. gap; note optimal gap\\n   - Log all ablation curves to ablation_results.json\\n\\n# PHASE 6: BASELINE COMPARISONS\\n1. Implement or load baseline methods:\\n   - LSTM-AE: 2-layer LSTM encoder→decoder, MSE reconstruction loss (Malhotra et al. 2015)\\n   - Anomaly Transformer: multi-head association learning (Xu et al. 2022, ICLR)\\n   - TranAD: transformer encoder-decoder with adversarial training (VLDB 2022)\\n   - DCDetector: dual-attention contrastive learning (KDD 2023)\\n2. Train each baseline on same train/val split as SN-CAL (3 seeds each)\\n3. Evaluate on same test sets with same metrics (raw F1, AUC-ROC, AUC-PR)\\n4. Report: baseline_results_seed_{s}.json per baseline\\n5. Comparison table: SN-CAL vs. all baselines, metrics×datasets\\n\\n# PHASE 7: REPRODUCIBILITY & OUTPUT\\n1. Log system info:\\n   - GPU model, CUDA version, torch version\\n   - CPU count, RAM, disk space\\n   - Python version, package versions (numpy, scipy, sklearn)\\n2. Create reproducibility checklist:\\n   - Code repository hash (git commit)\\n   - Random seed log (all 5 seeds used)\\n   - Hardware specs (as above)\\n   - Data versions (SMAP/MSL/SMD/PSM source URLs or hashes)\\n3. Package method_out.json with structure:\\n   {\\n     \\\"experiment\\\": \\\"SN-CAL Phase 2\\\",\\n     \\\"hypothesis\\\": \\\"Surrogate-negative contrastive learning captures nonlinear temporal structure\\\",\\n     \\\"date\\\": \\\"YYYY-MM-DD\\\",\\n     \\\"prerequisites\\\": {\\n       \\\"smap\\\": {\\\"bds_test_pval\\\": [...], \\\"pct_anomalies_nonlinear\\\": 0.XX, \\\"status\\\": \\\"PASS/FAIL\\\"},\\n       \\\"msl\\\": {...}, \\\"smd\\\": {...}, \\\"psm\\\": {...}\\n     },\\n     \\\"surrogate_quality\\\": {\\n       \\\"spec_similarity_mean\\\": 0.97,\\n       \\\"ac_ratio_mean\\\": 3.5,\\n       \\\"cached_surrogates_count\\\": 45000\\n     },\\n     \\\"results\\\": {\\n       \\\"linearization_variant\\\": {\\n         \\\"smap\\\": {\\\"f1_mean\\\": 0.XX, \\\"f1_std\\\": 0.XX, \\\"auc_roc_mean\\\": 0.XX, ...},\\n         \\\"msl\\\": {...}, \\\"smd\\\": {...}, \\\"psm\\\": {...}\\n       },\\n       \\\"knn_variant\\\": {...}\\n     },\\n     \\\"correlations\\\": {\\n       \\\"smap\\\": {\\\"r\\\": 0.XX, \\\"p\\\": 0.XX, \\\"ci_95\\\": [0.XX, 0.XX]},\\n       \\\"msl\\\": {...}, \\\"smd\\\": {...}, \\\"psm\\\": {...}\\n     },\\n     \\\"ablations\\\": {\\n       \\\"surrogate_type\\\": {\\\"iaaft_auc\\\": 0.XX, \\\"aaft_auc\\\": 0.XX, ...},\\n       \\\"surrogate_count\\\": {\\\"count_1_auc\\\": 0.XX, \\\"count_3_auc\\\": 0.XX, \\\"count_5_auc\\\": 0.XX, \\\"monotonic\\\": true/false},\\n       \\\"positive_gap\\\": {\\\"gap_1_auc\\\": 0.XX, \\\"gap_2_auc\\\": 0.XX, \\\"gap_5_auc\\\": 0.XX}\\n     },\\n     \\\"baseline_comparison\\\": {\\n       \\\"smap\\\": {\\\"sn_cal_f1\\\": 0.XX, \\\"lstm_ae_f1\\\": 0.XX, \\\"anomaly_transformer_f1\\\": 0.XX, ...},\\n       \\\"msl\\\": {...}, \\\"smd\\\": {...}, \\\"psm\\\": {...}\\n     },\\n     \\\"reproducibility\\\": {\\n       \\\"git_commit\\\": \\\"abc123def456\\\",\\n       \\\"seeds_used\\\": [0, 1, 2, 3, 4],\\n       \\\"gpu\\\": \\\"NVIDIA RTX A4500, 20GB VRAM\\\",\\n       \\\"torch_version\\\": \\\"2.1.0\\\",\\n       \\\"cuda_version\\\": \\\"12.1\\\",\\n       \\\"python_version\\\": \\\"3.12\\\",\\n       \\\"training_time_hours\\\": XX.X\\n     }\\n   }\\n4. Final deliverables:\\n   - method_out.json (above structure)\\n   - results/ directory with all per-seed, per-dataset JSON files\\n   - losses/ directory with training curves (losses_seed_{s}.csv)\\n   - ablations/ directory with loss curves and embedding plots\\n   - surrogates/ directory (cached IAAFT surrogates for reuse)\\n   - baselines/ directory with baseline results\",\n  \"fallback_plan\": \"FALLBACK SCENARIOS:\\n\\n1. IAAFT CONVERGENCE TIMEOUT\\n   - If IAAFT surrogate iteration exceeds 50 rounds or 5 minutes per window:\\n   - Switch to AAFT (non-iterative, O(L log L)) for that window batch\\n   - Log timeout count to metrics.json; flag datasets with high timeout rate\\n   - Continue experiment with partial surrogate pool (document in output)\\n\\n2. PREREQUISITE VALIDATION FAILS (< 50% ANOMALIES SHOW PHASE COHERENCE REDUCTION)\\n   - Proceed with encoder training anyway on all datasets (don't abort)\\n   - Flag dataset as \\\"conditional\\\" in results\\n   - Report AUC for datasets that pass prerequisite separately from those that fail\\n   - Interpret as evidence that the hypothesis holds for some anomaly types but not others\\n   - This is still informative and publishable (partial confirmation)\\n\\n3. CONTRASTIVE PRETRAINING LOSS DOES NOT CONVERGE\\n   - If loss plateaus before 20 epochs or diverges:\\n   - Reduce learning rate by 2x or switch to SGD with momentum=0.9\\n   - Increase batch normalization momentum from 0.1 to 0.3\\n   - If still diverges: reduce batch size to 64 (more gradient signal per step)\\n   - Log all optimizer changes to training_log.json\\n\\n4. EMBEDDING SPACE IS DEGENERATE (HIGH COLLAPSE)\\n   - If cosine_similarity(E(W1), E(W2)) ≈ 1.0 for all W_i (mode collapse):\\n   - Add L2 regularization on embeddings: loss += 0.01 * ||E(W)||^2\\n   - Reduce temperature τ from 0.07 to 0.05 (sharper negative ranking)\\n   - Increase number of hard negatives per batch (more temporal negatives)\\n\\n5. MEMORY OOM DURING SURROGATE GENERATION\\n   - If batch_size=32 for surrogate FFT exceeds GPU RAM:\\n   - Reduce to batch_size=16 or batch_size=8\\n   - Generate surrogates on CPU in parallel (multiprocessing.Pool) instead\\n   - Cache to disk immediately after generation\\n\\n6. BASELINE IMPLEMENTATIONS UNAVAILABLE\\n   - If TranAD or DCDetector repos are not accessible:\\n   - Use simplified baseline: standard LSTM-AE + reconstruction-threshold\\n   - Or implement Anomaly Transformer from arXiv paper (Xu et al. 2022) from scratch\\n   - Report which baselines were replaced and with what simplification\\n\\n7. MULTI-SEED TRAINING TIMEOUT\\n   - If 5 seeds cannot complete in 6h on single GPU:\\n   - Reduce epochs from 100 to 50 (early stop should catch this)\\n   - Run seeds 0,1,2 in 6h; report results with n=3 seeds instead of 5\\n   - Document wall-clock time per seed; extrapolate if possible\\n\\n8. BENCHMARK DATASET LOAD FAILURE\\n   - If HuggingFace dataset load fails (network error):\\n   - Check for local cache at ~/.cache/huggingface/datasets/\\n   - Download manually from NASA/eBay repos (URLs in hypothesis)\\n   - If unavailable: use synthetic ARIMA time series with injected anomalies (scikit-learn)\\n   - Document dataset substitution in method_out.json\\n\\nALL FALLBACK ACTIONS MUST BE LOGGED AND REPORTED IN method_out.json UNDER \\\"execution_notes\\\". DO NOT SILENTLY SUBSTITUTE OR SKIP COMPONENTS.\",\n  \"testing_plan\": \"TESTING PROGRESSION (Mini → Full):\\n\\n## UNIT TESTS (5 min):\\n1. Test IAAFT surrogate generation:\\n   - Generate surrogate for 1 window (len=120) from random series\\n   - Verify: output shape=(120,), dtype=float\\n   - Verify: power spectrum cosine_sim > 0.90\\n   - Verify: value distribution KS test p > 0.05\\n2. Test encoder forward pass:\\n   - Create random batch (bsz=4, channels=1, len=120)\\n   - Pass through encoder\\n   - Verify: output shape=(4, 128), ||output||=1 (normalized)\\n3. Test InfoNCE loss computation:\\n   - Create embeddings (bsz=4, dim=128)\\n   - Create 1 positive pair + 3 random negatives\\n   - Compute InfoNCE loss\\n   - Verify: loss is scalar, loss > 0, loss < 100 (not diverged)\\n4. Test data loader:\\n   - Load one batch from SMAP dataset\\n   - Verify: windows shape=(bsz, channels, len)\\n   - Verify: labels shape=(bsz,), dtype=int\\n   - Verify: no NaN/Inf values\\n\\n## MINI TEST (30 min):\\n1. Prerequisite validation on SMAP only:\\n   - Sample 500 normal + 500 anomalous windows\\n   - Compute BDS test on subset (embedding dim 2,3)\\n   - Report: % anomalies with reduced nonlinearity\\n   - Decision: PASS/FAIL (if FAIL, document and continue)\\n2. Surrogate generation on mini train set (100 windows):\\n   - Generate IAAFT surrogates\\n   - Verify: surrogate quality metrics (spec_sim, ac_ratio) match expectations\\n   - Time: should complete in <1 min for 100 windows\\n3. Train contrastive encoder for 3 epochs on SMAP train set:\\n   - Batch size=32, window_len=120\\n   - Verify: loss decreases over 3 epochs (≥10% drop)\\n   - Verify: embeddings become more separated (cosine_sim spread increases)\\n   - Log: loss_epoch0, loss_epoch1, loss_epoch2\\n4. Anomaly scoring on 100 test windows:\\n   - Compute linearization_score and knn_distance for each\\n   - Verify: scores in reasonable range (cosine [-1,1], distance [0, ∞))\\n   - Compute correlation with labels: r > 0 if hypothesis holds\\n   - Report: mean_score(normal), mean_score(anomaly); should differ\\n5. Validation F1:\\n   - Sweep threshold on 100 validation windows\\n   - Report: max F1 achieved, threshold value\\n   - Decision: if F1 > 0.5, hypothesis shows promise; continue to full run\\n\\n## FULL TEST (6h):\\n1. Phase 1: Prerequisite validation on ALL datasets (SMAP, MSL, SMD, PSM)\\n   - BDS test with full embedding dimensions (2-5)\\n   - Report: pct_anomalies_nonlinear per dataset\\n   - Decision: PASS (≥50%) or FLAG (< 50%) per dataset\\n2. Phase 2: Surrogate generation for all train windows\\n   - IAAFT surrogates cached to disk\\n   - Parallelize across available CPU cores (multiprocessing)\\n   - Time check: should complete in <1h for 100k+ windows\\n3. Phase 3: Train 5 independent encoder seeds\\n   - Run seeds 0-4 sequentially or in parallel if multi-GPU\\n   - Per seed: 50-100 epochs on full train set\\n   - Log: final loss per seed; should be similar (within 10%)\\n   - Verify: loss curves show convergence (no divergence)\\n4. Phase 4: Anomaly scoring on all test sets\\n   - Generate surrogates for test windows (cached if possible)\\n   - Compute both scoring variants (linearization + knn)\\n   - Time check: should complete in <1h\\n5. Phase 5: Evaluation metrics\\n   - Compute raw F1, AUC-ROC, AUC-PR for both variants\\n   - Compute point-biserial correlation (linearization score vs. labels)\\n   - Report: mean ± std across 5 seeds, 95% CI\\n   - Decision: AUC-ROC ≥ 0.80 on ≥2 datasets? Outperform random-negative baseline by ≥2 AUC points?\\n6. Phase 6: Ablations (verify monotonicity)\\n   - Surrogate type: IAAFT vs. AAFT vs. random-phase\\n   - Surrogate count: 1 vs. 3 vs. 5 (plot to inspect monotonicity)\\n   - Positive gap: 1 vs. 2 vs. 5\\n   - Report: AUC-ROC per ablation condition; flag if non-monotonic\\n7. Phase 7: Baseline comparisons\\n   - LSTM-AE, Anomaly Transformer, TranAD, DCDetector (3 seeds each)\\n   - Report: F1, AUC-ROC, AUC-PR per baseline\\n   - Comparison table: SN-CAL vs. baselines\\n8. Phase 8: Output assembly\\n   - Write method_out.json with all results, ablations, reproducibility info\\n   - Verify JSON schema (no missing fields, valid numbers)\\n   - Verify: all results directories exist and contain expected files\\n\\nCRITICAL DECISION GATES:\\n- After mini test: if loss doesn't decrease or F1 < 0.5, abort and debug encoder/loss\\n- After prerequisite validation: if < 50% anomalies show nonlinearity reduction on ALL datasets, flag as negative result but continue (informative failure)\\n- After full training: if AUC-ROC < 0.70 on all datasets, investigate whether contrastive signal is working (embedding visualization, loss curves)\\n- After ablations: if surrogate_count results are non-monotonic, inspect embedding distributions and loss curves to explain why (not a failure, but requires investigation)\"\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```

### [29] ASSISTANT · 2026-06-26 00:32:33 UTC

```
Perfect! I've completed the detailed plan for the SN-CAL experiment artifact. Here's what I've created:

## Summary

The plan in `.terminal_claude_agent_struct_out.json` provides a **complete, step-by-step roadmap** for implementing Surrogate-Negative Contrastive Anomaly Learning with the following key components:

### Core Plan Structure

**7 Implementation Phases:**
1. **Phase 1**: Phase-coherence prerequisite validation using BDS test on SMAP/MSL/SMD/PSM
2. **Phase 2**: IAAFT surrogate generation with quality validation (spectrum, distribution, temporal properties)
3. **Phase 3**: CNN encoder training with InfoNCE loss across 5 independent seeds
4. **Phase 4**: Two separate anomaly scoring variants (linearization score & k-NN distance)
5. **Phase 5**: Multi-seed evaluation with raw F1 (primary), AUC-ROC, AUC-PR metrics
6. **Phase 6**: Baseline comparisons (LSTM-AE, Anomaly Transformer, TranAD, DCDetector)
7. **Phase 7**: Reproducibility logging and method_out.json assembly

### Technical Specificity

- **Encoder architecture**: 4 residual Conv1D blocks → 128-dim L2-normalized embeddings
- **Contrastive training**: InfoNCE loss with τ=0.07, positive gaps {1,2,5}, bsz=128, 50-100 epochs
- **Ablations**: 3 groups covering surrogate type (IAAFT/AAFT/random-phase), count (1/3/5), and positive gaps
- **Metrics**: Raw F1 as primary (not PA-F1, citing Kim et al. AAAI 2022), with proper multi-seed statistics (mean ± std, 95% CI)
- **Correlation analysis**: Point-biserial r between linearization scores and anomaly labels

### Fallback Strategies

8 documented failure modes with recovery paths:
- IAAFT convergence timeout → switch to AAFT
- Prerequisite fails → proceed with conditional flagging
- Training divergence → reduce LR, adjust momentum
- Embedding collapse → L2 regularization + temperature tuning
- OOM → reduce batch size or CPU-based generation
- And more...

### Testing Progression

**Mini test (30 min)** → **Full test (6h)** with decision gates:
- Unit tests verify IAAFT, encoder, loss, data pipeline
- Mini training on 100 windows confirms loss descent and scoring correlation
- Full pipeline validates all phases with critical abort points

The plan is **concrete and immediately executable** — no vague hand-waving, every step includes specific algorithms, hyperparameters, and output formats based on research into IAAFT implementations, InfoNCE libraries, and modern time-series anomaly detection baselines.

Sources:
- [IAAFT Python Implementation](https://github.com/mlcs/iaaft)
- [InfoNCE PyTorch Library](https://github.com/RElbers/info-nce-pytorch)
- [TranAD Baseline Paper](https://arxiv.org/abs/2201.07284)
- [Anomaly Transformer (ICLR 2022)](https://arxiv.org/abs/2201.07284)
```
