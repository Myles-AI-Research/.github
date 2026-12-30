<img src="https://raw.githubusercontent.com/Myles-AI-Research/.github/main/profile/header.svg" width="100%" alt="Myles AI Research">

<p align="center">Independent AI research by <a href="https://github.com/Myles-Li">Myles Li</a> · <a href="https://github.com/Myles-AI-Research/.github/blob/main/profile/README.zh.md">中文</a></p>

## Can 11 numbers tell us what attention missed?

An attention layer should see a specific stretch of a sequence with **65,536 positions**. It misses one position or sees one extra. Can you tell which one from the output alone?

In this test, each position has a code. Setting the attention scores to zero makes the output the average of the visible codes. If numerical error stays within the stated bound, comparing **11 output values** with the expected average pinpoints that one change.

[Try one row](https://github.com/Myles-AI-Research/attention-visibility#try-one-row) · [Paper](https://github.com/Myles-AI-Research/attention-visibility/blob/main/manuscript/paper.pdf) · [Lean proof](https://github.com/Myles-AI-Research/attention-visibility/blob/main/checks/Contract.lean)

## 32 research questions

<details>
<summary><strong>Model architecture and memory</strong> · 8</summary>

Suppose the model gets a new piece of information. What can it still retrieve when the question finally arrives?

- How often can a residual mixer read the last value it wrote?<br>
  [residual-freshness](https://github.com/Myles-AI-Research/residual-freshness) · [PDF](https://github.com/Myles-AI-Research/residual-freshness/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/residual-freshness/blob/main/formal/Freshness.lean)

- Can noisy attention retrieve the latest update?<br>
  [robust-latest-read](https://github.com/Myles-AI-Research/robust-latest-read) · [PDF](https://github.com/Myles-AI-Research/robust-latest-read/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/robust-latest-read/blob/main/Blocks.lean)

- How wide must a linear memory be to recall the first symbol as reliably as possible?<br>
  [first-symbol-memory](https://github.com/Myles-AI-Research/first-symbol-memory) · [PDF](https://github.com/Myles-AI-Research/first-symbol-memory/blob/main/output/pdf/first-symbol.pdf) · [Lean](https://github.com/Myles-AI-Research/first-symbol-memory/blob/main/Memory.lean)

- How many records can an associative memory store if the query is noisy?<br>
  [single-score-memory](https://github.com/Myles-AI-Research/single-score-memory) · [PDF](https://github.com/Myles-AI-Research/single-score-memory/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/single-score-memory/blob/main/Memory.lean)

- Can softmax keep alternatives alive until a late query?<br>
  [softmax-branch-survival](https://github.com/Myles-AI-Research/softmax-branch-survival) · [PDF](https://github.com/Myles-AI-Research/softmax-branch-survival/blob/main/paper/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/softmax-branch-survival/blob/main/lean/Actual.lean)

- Do short-list tests predict what attention misses in long texts?<br>
  [short-menu-attention](https://github.com/Myles-AI-Research/short-menu-attention) · [PDF](https://github.com/Myles-AI-Research/short-menu-attention/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/short-menu-attention/blob/main/Batches.lean)

- When does splitting a softmax improve prediction?<br>
  [shared-softmax-kl](https://github.com/Myles-AI-Research/shared-softmax-kl) · [PDF](https://github.com/Myles-AI-Research/shared-softmax-kl/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/shared-softmax-kl/blob/main/Shared.lean)

- If we can revisit the data, how much memory do we need for one prediction?<br>
  [query-replay](https://github.com/Myles-AI-Research/query-replay) · [PDF](https://github.com/Myles-AI-Research/query-replay/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/query-replay/blob/main/Bounds.lean)

</details>

<details>
<summary><strong>Training and parameter updates</strong> · 8</summary>

What changes when you add a neuron, compress a checkpoint or merge several LoRA adapters?

- Can one more neuron lower the error floor even when no network attains it?<br>
  [jr313-lean](https://github.com/Myles-AI-Research/jr313-lean) · [PDF](https://github.com/Myles-AI-Research/jr313-lean/blob/main/JR313.pdf) · [Lean](https://github.com/Myles-AI-Research/jr313-lean/blob/main/JR313.lean)

- Can errors from compressing an Adam checkpoint surface several steps after a restart?<br>
  [adam-restart-precision](https://github.com/Myles-AI-Research/adam-restart-precision) · [PDF](https://github.com/Myles-AI-Research/adam-restart-precision/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/adam-restart-precision/blob/main/formal/Adam.lean)

- Can a change of coordinates preserve earlier predictions during Adam training?<br>
  [adam-subspace-limits](https://github.com/Myles-AI-Research/adam-subspace-limits) · [PDF](https://github.com/Myles-AI-Research/adam-subspace-limits/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/adam-subspace-limits/blob/main/Limits.lean)

- What rank does a merged LoRA need to preserve each task?<br>
  [lora-merge-capacity](https://github.com/Myles-AI-Research/lora-merge-capacity) · [PDF](https://github.com/Myles-AI-Research/lora-merge-capacity/blob/main/note.pdf) · [Lean](https://github.com/Myles-AI-Research/lora-merge-capacity/blob/main/Capacity.lean)

- Can we rule out a new neuron after seeing only some of its activations?<br>
  [ridge-gains](https://github.com/Myles-AI-Research/ridge-gains) · [PDF](https://github.com/Myles-AI-Research/ridge-gains/blob/main/output/pdf/ridge-gains.pdf) · [Lean](https://github.com/Myles-AI-Research/ridge-gains/blob/main/lean/Ridge/Gap.lean)

- How many rollouts can GRPO save without changing its mean update?<br>
  [grpo-rollout-limits](https://github.com/Myles-AI-Research/grpo-rollout-limits) · [PDF](https://github.com/Myles-AI-Research/grpo-rollout-limits/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/grpo-rollout-limits/blob/main/Limits.lean)

- How do MaxRL weights trade bias against update noise?<br>
  [centered-maxrl-weights](https://github.com/Myles-AI-Research/centered-maxrl-weights) · [PDF](https://github.com/Myles-AI-Research/centered-maxrl-weights/blob/main/paper/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/centered-maxrl-weights/blob/main/formal/Centered.lean)

- With only a few bits about the input, is its reordered version the best training target?<br>
  [bounded-training-targets](https://github.com/Myles-AI-Research/bounded-training-targets) · [PDF](https://github.com/Myles-AI-Research/bounded-training-targets/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/bounded-training-targets/blob/main/Hints.lean)

</details>

<details>
<summary><strong>Inference and deployment</strong> · 6</summary>

Once a model is running, how much work can we save without changing its output?

- How much communication does exact top-p sampling need across shards?<br>
  [sharded-nucleus-sampling](https://github.com/Myles-AI-Research/sharded-nucleus-sampling) · [PDF](https://github.com/Myles-AI-Research/sharded-nucleus-sampling/blob/main/output/pdf/nucleus.pdf) · [Lean](https://github.com/Myles-AI-Research/sharded-nucleus-sampling/blob/main/Core.lean)

- Can co-activation counts tell us where to place MoE experts?<br>
  [moe-placement-regret](https://github.com/Myles-AI-Research/moe-placement-regret) · [PDF](https://github.com/Myles-AI-Research/moe-placement-regret/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/moe-placement-regret/blob/main/Placement.lean)

- When does sign feedback make MoE routing less balanced?<br>
  [grouped-moe-sign-feedback](https://github.com/Myles-AI-Research/grouped-moe-sign-feedback) · [PDF](https://github.com/Myles-AI-Research/grouped-moe-sign-feedback/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/grouped-moe-sign-feedback/blob/main/Amplification.lean)

- If a verifier sees only a short label, how often can it reuse a proposed token?<br>
  [finite-label-selection](https://github.com/Myles-AI-Research/finite-label-selection) · [PDF](https://github.com/Myles-AI-Research/finite-label-selection/blob/main/paper/output/pdf/finite-labels-en.pdf) · [Lean](https://github.com/Myles-AI-Research/finite-label-selection/blob/main/lean/FiniteLabels.lean)

- How much dependence between parallel samples can one shared random choice preserve?<br>
  [parallel-sampling-shared-choices](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices) · [PDF](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices/blob/main/Choices.lean)

- When the input changes, what can we skip recomputing without changing the result?<br>
  [selective-recompute](https://github.com/Myles-AI-Research/selective-recompute) · [PDF](https://github.com/Myles-AI-Research/selective-recompute/blob/main/note.pdf) · [Lean](https://github.com/Myles-AI-Research/selective-recompute/blob/main/Watch.lean)

</details>

<details>
<summary><strong>Verification and distillation</strong> · 4</summary>

How can we tell whether two models saw the same text or whether a mask hid the right positions?

- Can a few output values reveal a missing or extra attention key?<br>
  [attention-visibility](https://github.com/Myles-AI-Research/attention-visibility) · [PDF](https://github.com/Myles-AI-Research/attention-visibility/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/attention-visibility/blob/main/checks/Contract.lean)

- When tokenizers differ, does distillation compare the same span of text?<br>
  [distillation-span-audit](https://github.com/Myles-AI-Research/distillation-span-audit) · [PDF](https://github.com/Myles-AI-Research/distillation-span-audit/blob/main/paper/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/distillation-span-audit/blob/main/lean/Alignment.lean)

- How many fixed unmasking orders can certify an adaptive policy?<br>
  [masked-order-audit](https://github.com/Myles-AI-Research/masked-order-audit) · [PDF](https://github.com/Myles-AI-Research/masked-order-audit/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/masked-order-audit/blob/main/Audit.lean)

- How accurately can a few extra bytes estimate tail probability at a new temperature?<br>
  [softmax-tail-mass](https://github.com/Myles-AI-Research/softmax-tail-mass) · [PDF](https://github.com/Myles-AI-Research/softmax-tail-mass/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/softmax-tail-mass/blob/main/Bounds.lean)

</details>

<details>
<summary><strong>Information and decisions</strong> · 6</summary>

If an agent can keep only a few records or run a few tests, which ones matter for its next decision?

- How much failure data should an agent keep to choose its first move after a skill upgrade?<br>
  [failure-records](https://github.com/Myles-AI-Research/failure-records) · [PDF](https://github.com/Myles-AI-Research/failure-records/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/failure-records/blob/main/formal/Proofs.lean)

- Can serial trials reveal the shortest parallel schedule?<br>
  [plan-checks](https://github.com/Myles-AI-Research/plan-checks) · [PDF](https://github.com/Myles-AI-Research/plan-checks/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/plan-checks/blob/main/Proof.lean)

- How many noisy links must we check to estimate the number of distinct sources?<br>
  [source-count-audits](https://github.com/Myles-AI-Research/source-count-audits) · [PDF](https://github.com/Myles-AI-Research/source-count-audits/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/source-count-audits/blob/main/proof/Anchor.lean)

- If first names and surnames match separately, do two lists share a full name?<br>
  [shared-witness-or-codes](https://github.com/Myles-AI-Research/shared-witness-or-codes) · [PDF](https://github.com/Myles-AI-Research/shared-witness-or-codes/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/shared-witness-or-codes/blob/main/Pairing.lean)

- Can a model learn longer sequences of shuffles from noisy examples of shorter ones?<br>
  [robust-permutation-composition](https://github.com/Myles-AI-Research/robust-permutation-composition) · [PDF](https://github.com/Myles-AI-Research/robust-permutation-composition/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/robust-permutation-composition/blob/main/Core.lean)

- Can adaptive sampling make an unbiased estimate of a weighted mean more accurate?<br>
  [unbiased-weighted-summation](https://github.com/Myles-AI-Research/unbiased-weighted-summation) · [PDF](https://github.com/Myles-AI-Research/unbiased-weighted-summation/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/unbiased-weighted-summation/blob/main/Proof.lean)

</details>

> I choose problems with Codex and other AI assistants. They do much of the reading, math, coding, testing and writing.
>
> Each Lean link opens one proof file. Some projects formalize only part of the argument. Each repository explains what Lean checked. Performance claims rely on separate experiments.

<p align="center"><a href="https://myles-li.github.io/Myles-Li/atlas.html#projects">Explore all projects</a></p>
