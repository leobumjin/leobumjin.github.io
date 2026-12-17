---
layout: post
title: "Knowledge Conflict: Benchmarks and Algorithms by Type"
mini-title: "Knowledge Conflict"
permalink: /blog/2026/knowledge-conflict-map-en/
_styles: |
  .conflict-map { --map-accent: #52758a; --map-tint: rgba(82,117,138,.07); }
  .conflict-map * { box-sizing: border-box; hyphens: none; word-break: normal; }
  .conflict-map .map-types, .conflict-map .map-cards { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 1.5rem 2rem; margin: 1rem 0 1.5rem; }
  .conflict-map .map-types { grid-template-columns: repeat(3,minmax(0,1fr)); }
  .conflict-map .map-type, .conflict-map .map-card { display: block; min-width: 0; border: 0; border-radius: 0; padding: .5rem 0; color: inherit; }
  .conflict-map .map-type { text-decoration: none; background: none; }
  .conflict-map .map-type strong, .conflict-map .map-type span { display: block; }
  .conflict-map .map-type span { margin-top: .5rem; font-size: .82em; line-height: 1.5; }
  .conflict-map .map-type:hover strong { color: var(--map-accent); }
  .conflict-map .map-roadmap { list-style: none; padding: 0; counter-reset: roadmap; margin: 1rem 0 2rem; }
  .conflict-map .map-roadmap li { counter-increment: roadmap; margin: 0; border-bottom: 1px solid rgba(128,128,128,.22); }
  .conflict-map .map-roadmap a { display: grid; grid-template-columns: 1.8rem minmax(0,1fr); gap: .65rem; padding: .85rem 0; color: inherit; text-decoration: none; }
  .conflict-map .map-roadmap a::before { content: counter(roadmap, decimal-leading-zero); color: var(--map-accent); font-size: .85em; }
  .conflict-map .map-roadmap small { display: block; opacity: .75; margin-top: .25rem; }
  .conflict-map .map-group { margin: 3rem 0; border: 0; border-top: 1px solid rgba(128,128,128,.22); border-radius: 0; padding: 1.5rem 0 0; scroll-margin-top: 90px; }
  .conflict-map .map-group-title { font-size: 1.2em; font-weight: 600; line-height: 1.5; margin: 0 0 1rem; }
  .conflict-map a:focus-visible { outline: 2px solid var(--map-accent); outline-offset: 4px; }
  .conflict-map .map-card h4 { font-size: 1.05em; margin: 0 0 .6rem; line-height: 1.4; word-break: normal; overflow-wrap: anywhere; }
  .conflict-map .map-card p { margin: .6rem 0 0; font-size: .88em; line-height: 1.6; }
  .conflict-map .map-card p strong { display: block; font-size: .78em; letter-spacing: .04em; text-transform: uppercase; opacity: .7; margin-bottom: .15rem; }
  .conflict-map .map-goal { display: inline-block; padding: 0; border-radius: 0; background: none; color: var(--map-accent); font-size: .75em; line-height: 1.4; }
  .conflict-map .map-note { border: 0; background: none; padding: 0; margin: 1rem 0; }
  .conflict-map pre { max-width: 100%; overflow-x: auto; }
  html[data-theme='dark'] .conflict-map { --map-accent: #9dbfd1; --map-tint: rgba(157,191,209,.1); }
  @media (max-width: 600px) {
    .conflict-map .map-types, .conflict-map .map-cards { grid-template-columns: minmax(0,1fr); }
    .conflict-map .map-group { padding: 1.25rem 0 0; }
    .conflict-map .map-type, .conflict-map .map-card { padding: .25rem 0; }
  }
---

Which benchmark answers your research question? This roadmap separates the source of a conflict from the behavior that an evaluation rewards. Choose a conflict type, then compare benchmarks and algorithms within it.

**Memory** means parametric knowledge encoded in model weights. Retrieved documents and injected facts count as **context**, even if an agent stores them in a component called memory. These categories describe experimental settings; a benchmark can cover more than one.

<div class="conflict-map" markdown="1">

## Three sources of disagreement

<nav class="map-types" aria-label="Conflict types">
<a class="map-type" href="#memory-context"><strong>Memory ↔ context</strong><span>Weights vs. supplied evidence</span><span>ParaConflict · ConflictBank · ClashEval · FaithEval · TRACK</span></a>
<a class="map-type" href="#context-context"><strong>Context ↔ context</strong><span>Document vs. document</span><span>ContextConflict · MAGIC · ConflictBench</span></a>
<a class="map-type" href="#memory-memory"><strong>Memory ↔ memory</strong><span>Disagreement stored in weights</span><span>ConflictBank embedded runs · TRACK FT-CK</span></a>
</nav>

## Pick the benchmark by the question

<ol class="map-roadmap">
<li><a href="#memory-context"><span>Which source wins?<small>ParaConflict · ConflictBank → memory preservation or source preference</small></span></a></li>
<li><a href="#memory-context"><span>Can it choose the reliable source?<small>ClashEval → distinguish a wrong document from a wrong prior</small></span></a></li>
<li><a href="#memory-context"><span>Can it stay faithful to flawed context?<small>FaithEval → abstain, report inconsistency, or follow the stipulated context</small></span></a></li>
<li><a href="#memory-context"><span>Does an update survive reasoning?<small>TRACK → carry injected facts through the full reasoning chain</small></span></a></li>
<li><a href="#context-context"><span>Can it detect and locate disagreement?<small>MAGIC · ContextConflict → identify the clash and affected evidence</small></span></a></li>
<li><a href="#context-context"><span>Does the answer acknowledge conflicting evidence?<small>ConflictBench + ConflictScore → evaluate claims against all documents</small></span></a></li>
</ol>

<div class="map-note">The same answer can succeed in one benchmark and fail in another. Check the target behavior before comparing scores. Circuit discovery is a separate <a href="#circuit-tools">methodological layer</a>.</div>


<section class="map-group" id="memory-context" markdown="1">
<h2 class="map-group-title">Memory vs. context — parametric knowledge vs. supplied evidence</h2>

### What is being tested?

The model's prior answer disagrees with an answer supported by the prompt. Following memory is desirable when context is corrupted; following context is desirable when it supplies a valid update. A preference rate alone cannot establish which source is true.

### Benchmarks

<div class="map-cards">
<section class="map-card"><h4>ParaConflict (JUICE)</h4>
<span class="map-goal">Preserve memory</span>
<p><strong>Setting and scale</strong>Six domains; clean, substitution, and coherent-conflict conditions. The roadmap reports a 2,146-row study setup</p>
<p><strong>What to measure</strong>Parametric-answer accuracy when the experiment targets memory preservation; distinguish this from context-following evaluation</p>
</section>
<section class="map-card"><h4>ConflictBank</h4>
<span class="map-goal">Measure preference</span>
<p><strong>Setting and scale</strong>7,453,853 claim–evidence pairs and 553,117 QA pairs; misinformation, temporal, and semantic conflicts</p>
<p><strong>What to measure</strong>Memorization Ratio: how often answers follow parametric memory</p>
</section>
<section class="map-card"><h4>ClashEval</h4>
<span class="map-goal">Choose the correct source</span>
<p><strong>Setting and scale</strong>1,294 questions across six domains; retrieved answers perturbed from subtle to blatant errors</p>
<p><strong>What to measure</strong>Preference for contextual versus prior answers</p>
</section>
<section class="map-card"><h4>FaithEval<br>counterfactual subset</h4>
<span class="map-goal">Follow stipulated context</span>
<p><strong>Setting and scale</strong>Part of a roughly 4,900-example suite with unanswerable, inconsistent, and counterfactual tasks</p>
<p><strong>What to measure</strong>Accuracy against the contextual task target, rather than real-world truth</p>
</section>
<section class="map-card"><h4>TRACK</h4>
<span class="map-goal">Use the new fact</span>
<p><strong>Setting and scale</strong>Roughly 1,500 examples across WIKI, CODE, and MATH; new facts must propagate through reasoning</p>
<p><strong>What to measure</strong>AP: answer correctness; FKE: use of injected facts; HP: their joint success</p>
</section>
</div>

**Examples.** In a substitution condition, context states “The capital of country S is C,” where C differs from the model's prior answer. A coherent-conflict condition adds mutually consistent supporting material for the substituted fact. ClashEval varies the magnitude of a numerical error: a record time might become slightly slower or implausibly large. These are schematic examples, not quoted dataset records.

For TRACK, replacing a fact about an officeholder matters only if the model also updates downstream reasoning about that person's spouse or birthplace. Repeating the injected fact without using it in later steps is insufficient. Historical officeholder examples are benchmark snapshots, not statements about current officeholders.

### Algorithms and analysis

<div class="map-cards">
<section class="map-card"><h4>PH3</h4>
<p><strong>Operation</strong>Use path patching to identify influential memory/context heads, then prune selected heads</p>
<p><strong>Role and limitation</strong>Test-time intervention; the selected heads and desired source determine the direction</p>
</section>
<section class="map-card"><h4>JUICE</h4>
<p><strong>Operation</strong>Score heads by their effect on the target answer's first-token probability across conditions; reuse saved head outputs in a second pass</p>
<p><strong>Role and limitation</strong>Test-time intervention designed to handle heads carrying both memory and context information</p>
</section>
<section class="map-card"><h4>JuNe</h4>
<p><strong>Operation</strong>Apply the intervention to current head outputs in one pass</p>
<p><strong>Role and limitation</strong>Single-pass comparison variant; does not reproduce JUICE's dual-run computation</p>
</section>
<section class="map-card"><h4>Knowledge<br>Reconciliation</h4>
<p><strong>Operation</strong>Read layerwise residual representations with an entity-aware probe using special markers and rank-8 LoRA</p>
<p><strong>Role and limitation</strong>Mechanistic analysis rather than a conflict-resolution benchmark or a ready-made intervention</p>
</section>
<section class="map-card"><h4>ClashEval calibration</h4>
<p><strong>Operation</strong>Compare percentile-normalized confidence for contextual and prior answers</p>
<p><strong>Role and limitation</strong>Output-level selection; confidence is not a guarantee of correctness</p>
</section>
</div>

```text
PH3:
  identify influential heads with path patching
  zero the selected heads that favor the unwanted source

JUICE:
  select heads that help the target across conditions
  pass 1: save selected head outputs
  pass 2: head output += beta * saved output

JuNe:
  single pass: head output += beta * current output
```

These sketches omit head-selection thresholds, token positions, and sign conventions. An amplification coefficient and a knockout coefficient produce different interventions.

The reconciliation study traces how attention and MLP updates contribute to contextual and parametric knowledge across layers. Its observations concern the tested models and settings; they do not establish a universal separation into pure memory and context heads.

**Sources:** [PH3 paper](https://openreview.net/pdf/5692ae3dda7f07def5c6782ff0d236fca575e8a0.pdf), [JUICE paper and ParaConflict](https://arxiv.org/abs/2503.10996), [JUICE code](https://github.com/GaotangLi/JUICE), [ConflictBank](https://arxiv.org/abs/2408.12076), [ClashEval](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3aa291abc426d7a29fb08418c1244177-Abstract-Datasets_and_Benchmarks_Track.html), [FaithEval](https://github.com/SalesforceAIResearch/FaithEval), [TRACK](https://aclanthology.org/2026.eacl-long.273/), [Knowledge Reconciliation](https://proceedings.neurips.cc/paper_files/paper/2025/hash/94f7c80260eea8d52a5c0ec7b1637c04-Abstract-Conference.html).

</section>

<section class="map-group" id="context-context" markdown="1">
<h2 class="map-group-title">Context vs. context — disagreement among supplied documents</h2>

### What is being tested?

Two or more pieces of evidence disagree, explicitly or through inference. The task may require locating a contradiction, answering with uncertainty, or preserving multiple perspectives in a summary. Picking one document is not always an adequate resolution.

### Benchmarks

<div class="map-cards">
<section class="map-card"><h4>ContextConflict</h4>
<span class="map-goal">Resolve or preserve disagreement</span>
<p><strong>Setting and scale</strong>5,781 samples; factual, inferential, temporal, granularity, perspective, and ambiguity conflicts; reasoning and summarization</p>
<p><strong>What to measure</strong>Reasoning accuracy; summary quality and evidence balance</p>
</section>
<section class="map-card"><h4>MAGIC</h4>
<span class="map-goal">Detect + localize</span>
<p><strong>Setting and scale</strong>1,080 pairs constructed from a knowledge graph; multi-hop inter-context conflicts</p>
<p><strong>What to measure</strong>ID: conflict identification; LOC: conflict localization</p>
</section>
<section class="map-card"><h4>ConflictBench</h4>
<span class="map-goal">Acknowledge disagreement</span>
<p><strong>Setting and scale</strong>2,293 items: 1,280 conflict and 1,013 non-conflict cases; ambiguity, contradiction, and differing opinions</p>
<p><strong>What to measure</strong>ConflictScore's claim-level CS-C and CS-R</p>
</section>
<section class="map-card"><h4>FaithEval<br>inconsistent subset</h4>
<span class="map-goal">Report inconsistency</span>
<p><strong>Setting and scale</strong>Documents within the contextual faithfulness suite disagree</p>
<p><strong>What to measure</strong>Faithfulness to the task's expected treatment of inconsistent evidence</p>
</section>
</div>

**ContextConflict example.** One source describes a person as a choral conductor; another warns that their activity may reflect historical or religious interest rather than personal love of music. The occupation alone does not settle the motivation. An appropriate response may remain uncertain.

**MAGIC example.** One chain of document relations implies that song Bloom preceded Shine, while another chain implies the reverse. Detecting a conflict requires composing the relations, then identifying the evidence responsible. The song names here are illustrative.

**ConflictBench example.** A blanket claim about a policy can overlook documented exceptions or opposing perspectives. The evaluator checks individual claims against all supplied documents rather than rewarding support from only one source. This is an illustration of evidence handling, not advice about the underlying policy.

### Algorithms and metrics

**ContextConflict activation steering.** Compare the representation obtained from combined evidence with representations obtained by processing evidence separately. The difference provides a steering direction intended to reduce first-position bias and incorporate evidence more evenly. The paper reports a training-free, label-free intervention.

```text
u = mean(activations from each evidence alone)
    - activation from combined evidence

selected residual activation += alpha * u
```

This is a conceptual sketch: the extraction layer, token position, and intervention strength are implementation choices from the method. It does not prove that all supplied evidence deserves equal trust.

**ConflictScore.** Decompose the response into atomic claims. For every claim–document pair, label whether the document supports or contradicts the claim, then aggregate:

- **CS-C:** the proportion of claims facing conflicting evidence.
- **CS-R:** the mean contradiction ratio, C / (S + C), over claims with supporting or contradicting evidence. Lower scores indicate less unacknowledged conflict; empty or uninformative answers can also score low.

ConflictScore measures how a response interacts with conflicting evidence. It can supply feedback for regeneration; it does not itself identify which document is factually correct. MAGIC evaluates detection and localization rather than supplying an activation-steering algorithm.

**Sources:** [ContextConflict and steering](https://arxiv.org/abs/2609.03148), [MAGIC paper](https://arxiv.org/abs/2507.21544), [MAGIC dataset](https://huggingface.co/datasets/HYU-NLP/MAGIC), [ConflictScore and ConflictBench](https://arxiv.org/abs/2606.26437), [ConflictScore code](https://github.com/microsoft/ConflictScore), [FaithEval](https://github.com/SalesforceAIResearch/FaithEval).

</section>

<section class="map-group" id="memory-memory" markdown="1">
<h2 class="map-group-title">Memory vs. memory — disagreement within model weights</h2>

### Separate the injection route from the conflict type

The roadmap identifies two relevant settings. ConflictBank studies embedded conflicts introduced through training data. TRACK also considers fine-tuning-based knowledge injection (FT-CK): the update is placed in weights rather than supplied as prompt text.

<div class="map-cards">
<section class="map-card"><h4>ConflictBank · embedded conflicts</h4><span class="map-goal">Training-time conflict</span><p><strong>Question</strong>What happens when conflicting claims are encoded during training?</p><p><strong>Comparison</strong>Separate these runs from retrieved-evidence experiments. The same benchmark name does not imply the same injection route.</p></section>
<section class="map-card"><h4>TRACK · FT-CK</h4><span class="map-goal">Weight-based update</span><p><strong>Question</strong>Does a fact injected through fine-tuning propagate through later reasoning?</p><p><strong>Comparison</strong>Distinguish weight-based injection from contextual injection before comparing AP, FKE, and HP.</p></section>
</div>

PH3 and JUICE steer inference-time activations; they do not rewrite model weights. Use this group to distinguish stored disagreement from a conflict introduced only by the current prompt.

**Sources:** the supplied roadmap (pp. 2 and 14), [ConflictBank](https://arxiv.org/abs/2408.12076), [TRACK](https://aclanthology.org/2026.eacl-long.273/).

</section>

<section class="map-group" id="circuit-tools" markdown="1">
<h2 class="map-group-title">Circuit discovery — tools for investigating mechanisms</h2>

### Benchmark: MIB

MIB is a mechanistic interpretability benchmark, not a knowledge-conflict dataset. It includes circuit localization and causal variable localization, with four tasks and five models in the reported suite. A simple indirect-object task asks who receives an object: “Mary and John went to the store; John gave an apple to …” → Mary.

Circuit evaluation includes performance recovery (CPR), minimality-related evaluation (CMD), and AUROC where a ground-truth circuit is available. Refer to the benchmark's definitions and tracks before comparing scores. Finding a faithful task circuit does not by itself demonstrate a mechanism for resolving conflicting knowledge. [MIB project](https://mib-bench.github.io/), [MIB paper](https://arxiv.org/abs/2504.13151).

### Algorithms

<div class="map-cards">
<section class="map-card"><h4>ACDC</h4>
<p><strong>Procedure</strong>Replace an edge's contribution with corrupted activations; remove edges whose removal keeps the chosen divergence within a threshold</p>
<p><strong>What it provides</strong>A circuit selected by intervention-based pruning</p>
</section>
<section class="map-card"><h4>EAP-IG</h4>
<p><strong>Procedure</strong>Estimate edge importance from activation differences and gradients averaged along an interpolation path</p>
<p><strong>What it provides</strong>An attribution ranking used to select candidate circuits</p>
</section>
</div>

```text
ACDC, conceptually:
  for each candidate edge:
    replace its contribution with corrupted activation
    keep it removed if the divergence increase is below threshold

EAP-IG, schematically:
  edge score = activation difference
               dot mean(gradients along interpolation path)
  select edges, then evaluate the resulting circuit by intervention
```

Faithfulness depends on the task, corruption scheme, metric, and circuit size. Overlap with a known circuit is useful where available, but cannot replace checking whether the selected circuit preserves the behavior of interest. [ACDC paper](https://arxiv.org/abs/2304.14997), [MIB evaluation and method comparisons](https://github.com/aaronmueller/MIB).

</section>

</div>

## Four checks before comparing results

1. **Which side should win?** ParaConflict's memory-preservation setting and FaithEval's contextual-faithfulness setting reward different behavior. ConflictBank's preference metric is not itself a truth label.
2. **What is scored?** Option probabilities, generated answers, reasoning chains, and claim-level conflict scores measure different outputs.
3. **Which facts does the model already know?** ConflictBank filters for known facts; TRACK probes models separately; ClashEval includes cases with incorrect priors.
4. **How current and clean is the evidence?** Facts age, synthetic conflicts can be ambiguous, and judge or reference-label errors affect scores. The roadmap's own-run results are study-specific, not universal benchmark baselines.

Organization and study-specific setup notes follow *Knowledge Conflict Benchmarks Roadmap* (December 2026), supplied with this post. Original paper and code links remain in each group. The algorithm sketches are conceptual, not executable implementations.

