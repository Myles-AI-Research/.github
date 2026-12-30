<img src="https://raw.githubusercontent.com/Myles-AI-Research/.github/main/profile/header.svg" width="100%" alt="Myles AI Research">

<p align="center"><a href="https://github.com/Myles-Li/Myles-Li/blob/main/README.zh.md">Myles Li</a> 的个人 AI 研究项目 · <a href="https://github.com/Myles-AI-Research">English</a></p>

## 用 11 个数找出注意力层漏看的位置

一段序列有 **65,536 个位置**，注意力层应该只能看到其中一段。如果它漏看了一个位置，或多看了一个，只看输出能找出是哪一个吗？

测试时，先给每个位置分配一组编码，再把注意力分数都设为零。这样，输出就是所有可见位置的编码均值。只要数值误差在规定范围内，把输出的 **11 个数** 和预期均值一比，就能找出那个位置。

[试算一行](https://github.com/Myles-AI-Research/attention-visibility#try-one-row) · [论文 PDF](https://github.com/Myles-AI-Research/attention-visibility/blob/main/manuscript/paper.pdf) · [Lean 证明](https://github.com/Myles-AI-Research/attention-visibility/blob/main/checks/Contract.lean)

## 32 个研究问题

<details>
<summary><strong>模型架构与记忆</strong> · 8</summary>

模型刚收到一条新信息。等到真正提问时，它还记得多少？

- 残差混合器有多少次能读到自己刚写入的信息？<br>
  [residual-freshness](https://github.com/Myles-AI-Research/residual-freshness) · [PDF](https://github.com/Myles-AI-Research/residual-freshness/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/residual-freshness/blob/main/formal/Freshness.lean)

- 带噪声的注意力能找回最近一次更新吗？<br>
  [robust-latest-read](https://github.com/Myles-AI-Research/robust-latest-read) · [PDF](https://github.com/Myles-AI-Research/robust-latest-read/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/robust-latest-read/blob/main/Blocks.lean)

- 线性记忆需要多宽，才能尽量可靠地记住第一个符号？<br>
  [first-symbol-memory](https://github.com/Myles-AI-Research/first-symbol-memory) · [PDF](https://github.com/Myles-AI-Research/first-symbol-memory/blob/main/output/pdf/first-symbol.pdf) · [Lean](https://github.com/Myles-AI-Research/first-symbol-memory/blob/main/Memory.lean)

- 当查询有误差时，联想记忆还能存多少条记录？<br>
  [single-score-memory](https://github.com/Myles-AI-Research/single-score-memory) · [PDF](https://github.com/Myles-AI-Research/single-score-memory/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/single-score-memory/blob/main/Memory.lean)

- 很晚才知道该选哪条路，softmax 能把备选方案保留到那时吗？<br>
  [softmax-branch-survival](https://github.com/Myles-AI-Research/softmax-branch-survival) · [PDF](https://github.com/Myles-AI-Research/softmax-branch-survival/blob/main/paper/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/softmax-branch-survival/blob/main/lean/Actual.lean)

- 短列表里总选对，到了长文还会漏掉重要段落吗？<br>
  [short-menu-attention](https://github.com/Myles-AI-Research/short-menu-attention) · [PDF](https://github.com/Myles-AI-Research/short-menu-attention/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/short-menu-attention/blob/main/Batches.lean)

- 把一个 softmax 拆成多个，什么时候能让预测更准？<br>
  [shared-softmax-kl](https://github.com/Myles-AI-Research/shared-softmax-kl) · [PDF](https://github.com/Myles-AI-Research/shared-softmax-kl/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/shared-softmax-kl/blob/main/Shared.lean)

- 如果能回看原始数据，做一次预测还需要记住多少信息？<br>
  [query-replay](https://github.com/Myles-AI-Research/query-replay) · [PDF](https://github.com/Myles-AI-Research/query-replay/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/query-replay/blob/main/Bounds.lean)

</details>

<details>
<summary><strong>训练与参数更新</strong> · 8</summary>

多加一个神经元、压缩检查点，或是合并几个 LoRA，会带来什么变化？

- 误差只能无限接近下限时，多加一个神经元还能让下限更低吗？<br>
  [jr313-lean](https://github.com/Myles-AI-Research/jr313-lean) · [PDF](https://github.com/Myles-AI-Research/jr313-lean/blob/main/JR313.pdf) · [Lean](https://github.com/Myles-AI-Research/jr313-lean/blob/main/JR313.lean)

- 用压缩过的 Adam 检查点恢复训练，误差会不会几步之后才显现？<br>
  [adam-restart-precision](https://github.com/Myles-AI-Research/adam-restart-precision) · [PDF](https://github.com/Myles-AI-Research/adam-restart-precision/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/adam-restart-precision/blob/main/formal/Adam.lean)

- 换一套坐标，能让 Adam 训练保留旧任务的预测吗？<br>
  [adam-subspace-limits](https://github.com/Myles-AI-Research/adam-subspace-limits) · [PDF](https://github.com/Myles-AI-Research/adam-subspace-limits/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/adam-subspace-limits/blob/main/Limits.lean)

- 把多个 LoRA 合并后，秩至少要多大才能兼顾各项任务？<br>
  [lora-merge-capacity](https://github.com/Myles-AI-Research/lora-merge-capacity) · [PDF](https://github.com/Myles-AI-Research/lora-merge-capacity/blob/main/note.pdf) · [Lean](https://github.com/Myles-AI-Research/lora-merge-capacity/blob/main/Capacity.lean)

- 能否只看部分激活值，就排除不值得添加的神经元？<br>
  [ridge-gains](https://github.com/Myles-AI-Research/ridge-gains) · [PDF](https://github.com/Myles-AI-Research/ridge-gains/blob/main/output/pdf/ridge-gains.pdf) · [Lean](https://github.com/Myles-AI-Research/ridge-gains/blob/main/lean/Ridge/Gap.lean)

- 保持平均更新不变时，GRPO 最多能少生成多少条回答？<br>
  [grpo-rollout-limits](https://github.com/Myles-AI-Research/grpo-rollout-limits) · [PDF](https://github.com/Myles-AI-Research/grpo-rollout-limits/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/grpo-rollout-limits/blob/main/Limits.lean)

- 生成次数固定时，怎样权衡 MaxRL 更新的偏差和噪声？<br>
  [centered-maxrl-weights](https://github.com/Myles-AI-Research/centered-maxrl-weights) · [PDF](https://github.com/Myles-AI-Research/centered-maxrl-weights/blob/main/paper/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/centered-maxrl-weights/blob/main/formal/Centered.lean)

- 只给几比特输入提示，直接预测重排结果是最好的训练目标吗？<br>
  [bounded-training-targets](https://github.com/Myles-AI-Research/bounded-training-targets) · [PDF](https://github.com/Myles-AI-Research/bounded-training-targets/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/bounded-training-targets/blob/main/Hints.lean)

</details>

<details>
<summary><strong>推理与部署</strong> · 6</summary>

模型跑起来以后，要保持输出不变，哪些计算和通信可以省掉？

- 词表分散在多张卡上，做一次精确的 top-p 采样要交换多少信息？<br>
  [sharded-nucleus-sampling](https://github.com/Myles-AI-Research/sharded-nucleus-sampling) · [PDF](https://github.com/Myles-AI-Research/sharded-nucleus-sampling/blob/main/output/pdf/nucleus.pdf) · [Lean](https://github.com/Myles-AI-Research/sharded-nucleus-sampling/blob/main/Core.lean)

- 只统计哪些 MoE 专家经常同时启用，够不够决定把它们放在哪里？<br>
  [moe-placement-regret](https://github.com/Myles-AI-Research/moe-placement-regret) · [PDF](https://github.com/Myles-AI-Research/moe-placement-regret/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/moe-placement-regret/blob/main/Placement.lean)

- 按负载增减路由分数，何时反而让专家分配更失衡？<br>
  [grouped-moe-sign-feedback](https://github.com/Myles-AI-Research/grouped-moe-sign-feedback) · [PDF](https://github.com/Myles-AI-Research/grouped-moe-sign-feedback/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/grouped-moe-sign-feedback/blob/main/Amplification.lean)

- 只看简短标签，验证器还能复用多大比例的候选词元？<br>
  [finite-label-selection](https://github.com/Myles-AI-Research/finite-label-selection) · [PDF](https://github.com/Myles-AI-Research/finite-label-selection/blob/main/paper/output/pdf/finite-labels-en.pdf) · [Lean](https://github.com/Myles-AI-Research/finite-label-selection/blob/main/lean/FiniteLabels.lean)

- 并行采样时，共用一次随机选择能保留多少样本间的依赖关系？<br>
  [parallel-sampling-shared-choices](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices) · [PDF](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices/blob/main/Choices.lean)

- 输入变化后，哪些计算能安全跳过而不改变结果？<br>
  [selective-recompute](https://github.com/Myles-AI-Research/selective-recompute) · [PDF](https://github.com/Myles-AI-Research/selective-recompute/blob/main/note.pdf) · [Lean](https://github.com/Myles-AI-Research/selective-recompute/blob/main/Watch.lean)

</details>

<details>
<summary><strong>核验与蒸馏</strong> · 4</summary>

两个模型看到的是同一段文字吗？注意力掩码遮住的位置对吗？

- 只看几个输出值，能找出注意力多看或漏看的位置吗？<br>
  [attention-visibility](https://github.com/Myles-AI-Research/attention-visibility) · [PDF](https://github.com/Myles-AI-Research/attention-visibility/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/attention-visibility/blob/main/checks/Contract.lean)

- 两个模型分词不同，蒸馏时比较的是同一段文字吗？<br>
  [distillation-span-audit](https://github.com/Myles-AI-Research/distillation-span-audit) · [PDF](https://github.com/Myles-AI-Research/distillation-span-audit/blob/main/paper/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/distillation-span-audit/blob/main/lean/Alignment.lean)

- 检查多少种固定填词顺序，才能给动态填词策略的误差划出上限？<br>
  [masked-order-audit](https://github.com/Myles-AI-Research/masked-order-audit) · [PDF](https://github.com/Myles-AI-Research/masked-order-audit/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/masked-order-audit/blob/main/Audit.lean)

- 温度变了，额外几字节能把尾部总概率估得多准？<br>
  [softmax-tail-mass](https://github.com/Myles-AI-Research/softmax-tail-mass) · [PDF](https://github.com/Myles-AI-Research/softmax-tail-mass/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/softmax-tail-mass/blob/main/Bounds.lean)

</details>

<details>
<summary><strong>信息与决策</strong> · 6</summary>

如果只能保留几条记录，或是做几次测试，哪些会影响下一步的选择？

- 学会新技能后要选对第一步，智能体事先得保留多少失败信息？<br>
  [failure-records](https://github.com/Myles-AI-Research/failure-records) · [PDF](https://github.com/Myles-AI-Research/failure-records/blob/main/manuscript/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/failure-records/blob/main/formal/Proofs.lean)

- 只做串行试验，能找出耗时最短的并行方案吗？<br>
  [plan-checks](https://github.com/Myles-AI-Research/plan-checks) · [PDF](https://github.com/Myles-AI-Research/plan-checks/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/plan-checks/blob/main/Proof.lean)

- 记录间的关联有错，最少复核多少对才能估计来源数量？<br>
  [source-count-audits](https://github.com/Myles-AI-Research/source-count-audits) · [PDF](https://github.com/Myles-AI-Research/source-count-audits/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/source-count-audits/blob/main/proof/Anchor.lean)

- 两张名单里的姓和名分别都对得上，怎样判断有没有相同的全名？<br>
  [shared-witness-or-codes](https://github.com/Myles-AI-Research/shared-witness-or-codes) · [PDF](https://github.com/Myles-AI-Research/shared-witness-or-codes/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/shared-witness-or-codes/blob/main/Pairing.lean)

- 只看有噪声的短序列样例，模型能学会执行更长的重排指令吗？<br>
  [robust-permutation-composition](https://github.com/Myles-AI-Research/robust-permutation-composition) · [PDF](https://github.com/Myles-AI-Research/robust-permutation-composition/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/robust-permutation-composition/blob/main/Core.lean)

- 根据前几次回答选择下一项，能让加权平均的无偏估计更准吗？<br>
  [unbiased-weighted-summation](https://github.com/Myles-AI-Research/unbiased-weighted-summation) · [PDF](https://github.com/Myles-AI-Research/unbiased-weighted-summation/blob/main/paper.pdf) · [Lean](https://github.com/Myles-AI-Research/unbiased-weighted-summation/blob/main/Proof.lean)

</details>

> 我和 Codex 等 AI 助手一起选题。它们承担了大部分文献阅读、推导、编程、测试和写作。
>
> 每个 Lean 链接都指向一份证明文件。有些项目只形式化了部分论证。各仓库会说明 Lean 核验了哪些结论，涉及实际性能的结果则要看实验。

<p align="center"><a href="https://myles-li.github.io/Myles-Li/atlas.html?lang=zh#projects">查看全部项目</a></p>
