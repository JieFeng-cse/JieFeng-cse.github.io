---
layout: blog_post
title: "What If Your RL Critic Came Pretrained?"
title_zh: "如果强化学习的 Critic 是预训练好的？"
date: 2026-12-09
permalink: /blog/what-if-your-rl-critic-came-pretrained/
bilingual: true
summary: "Adapting off-the-shelf tabular foundation models to estimate RL state values zero-shot in-context—and visualizing which physical past experiences cross-row attention retrieves along unseen robot rollouts."
image: /images/blog/rl-value-tabfm/fig6_running_value_trajectories_crash_vs_survive.png
teaser_video: /images/blog/rl-value-tabfm/video1_ant_multimodel_attention_rollout.mp4
code_url: https://github.com/JieFeng-cse/tabpfn-value
---

One of the challenges in on-policy actor-critic methods such as PPO is that the critic learns a moving target. As the actor improves, its value function $$V^\pi$$ changes, and the critic must continually adapt.

This matters more than it might seem. [Recent work at ICML 2025](https://proceedings.mlr.press/v267/wang25em.html) shows that improving value estimation alone can make vanilla policy gradient competitive with PPO on several continuous control tasks. Learning a good critic is an important part of learning a good policy.

**What if adapting the critic to a new policy only required changing its context?**

I tried a simple experiment with [Tabular foundation models](https://www.nature.com/articles/s41586-024-08328-6), using open checkpoints. Given a few thousand state-return pairs from a policy, can it estimate value along unseen trajectories without a single gradient update?

![Running value trajectories](/images/blog/rl-value-tabfm/fig6_running_value_trajectories_crash_vs_survive.png)

*Figure 1. Running value predictions along unseen trajectories in Hopper, Ant, and Humanoid. Black: realized discounted return-to-go. Orange: trained PPO critic. Purple and green: frozen TabPFN v2 and KumoTabular.*

Look closely at Ant. TabPFN v2 and the PPO critic capture remarkably similar peaks and valleys, even when both deviate from the realized return. A general-purpose tabular model appears to recover much of the same value structure as a critic trained through millions of environment interactions.

[Code and experiments on GitHub](https://github.com/JieFeng-cse/tabpfn-value).

## Value estimation as in-context regression

For a fixed policy, value estimation is a regression problem:

$$
V^\pi(s_t)=\mathbb E_\pi[G_t\mid s_t],
\qquad G_t=\sum_{k=t}^{T-1}\gamma^{k-t}r_k.
$$

For each selected PPO checkpoint, I freeze the policy and collect two sets of rollouts: 200 for context and 50 for evaluation. From the context rollouts, I sample 3,000 timesteps. Each becomes one row in a regression table:

- **Input:** $$w_t$$, the current kinematic state augmented with features from a causal 16-step history window, including finite differences, moving averages, torso orientation, and stability margins.
- **Target:** $$G_t$$, the discounted return-to-go computed from the remaining rewards in that rollout.

Given this labeled context table $$\mathcal D_\pi$$, I ask TabPFN to predict the return-to-go at every timestep of an unseen evaluation rollout from the same policy:

$$
\hat V_t=\operatorname{TabPFN}(w_t\mid\mathcal D_\pi).
$$

The query features contain only current and past states. TabPFN has no access to the query rewards, actions, or future states. Plotting its predictions over time gives the purple curves in Figure 1. The black curves are the realized returns computed from the evaluation rollouts, using $$\gamma=0.99$$. Rollouts are extended to 1,500 steps when possible to reduce truncation effects.

**To evaluate a different policy, we simply replace the context table.** This connects naturally to earlier work on [policy-conditioned value functions](https://arxiv.org/abs/2010.09536) and [in-context temporal difference learning](https://arxiv.org/abs/2405.13861).

## What is a critic actually learning?

The similarity between Tabular foundation models and the PPO critic interests me more than their absolute prediction errors. How does a model that has never been trained for reinforcement learning recover such similar value patterns?

Last summer at Amazon, I worked on training and understanding tabular foundation models. We plan to share our findings on their learning mechanism. Recent studies by [Biloš et al. (2026)](https://arxiv.org/abs/2605.21288) and [Shaheen et al. (2026)](https://arxiv.org/abs/2608.17957) point toward a mechanism based on representation learning and retrieval. 

This perspective is particularly interesting for value estimation. Two robot states can differ considerably in their raw coordinates while having similar prospects for future reward. Features such as posture, velocity, and gait statistics may help expose these similarities. On Ant, however, TabPFN achieves nearly the same aggregate prediction accuracy with the instantaneous state alone as with the engineered history features. This raises a question: how much of the relevant representation can the model construct on its own?

To explore this, I recorded the cross-row attention weights of TabPFN and [KumoTabular](https://huggingface.co/nvidia/Kumo-Tabular) over the 3,000 context states at each timestep of an unseen rollout. A simple attention-weighted average of context returns,

$$
\tilde V_t=\sum_i \alpha_{t,i}G_i,
$$

closely tracks each model's final prediction on the evaluated Ant states, with $$r>0.99$$ in the final readout layers. In contrast, the same calculation using attention from TabPFN's first block is negatively correlated with its final predictions. The agreement emerges in deeper layers.

But what do the models actually retrieve? Since every context example corresponds to a physical state, we can reconstruct the robot snapshots that receive the highest and lowest attention and visualize them alongside the query trajectory.

<figure class="post-video">
  <video controls autoplay loop muted playsinline preload="metadata">
    <source src="/images/blog/rl-value-tabfm/video1_ant_multimodel_attention_rollout.mp4" type="video/mp4">
  </video>
  <figcaption><em>Video 1.</em> Attention-based retrieval along an unseen Ant rollout (Episode #222). Left: the live query trajectory. Middle: historical snapshots receiving the highest attention from TabPFN and KumoTabular, selected from 200 context episodes. Right: a context snapshot receiving near-zero attention.</figcaption>
</figure>

**Watch what happens when the Ant falls.** During upright locomotion at $$t=247$$, both models attend to fast, upright states from different past episodes. They assign near-zero weight to stationary or inverted states. Around $$t\approx590$$, the Ant catches a leg and flips onto its back. Both models shift their attention toward fallen robots from earlier episodes, retrieving examples with much lower returns as the predicted value drops.

Interestingly, TabPFN retrieves low-return, inverted states just as sharply as KumoTabular, yet its final value prediction settles at a higher plateau. The discrepancy appears to arise in its piecewise output head rather than in the retrieval of relevant physical states.

<figure class="post-video">
  <video controls autoplay loop muted playsinline preload="metadata">
    <source src="/images/blog/rl-value-tabfm/video2_humanoid_multimodel_attention_rollout.mp4" type="video/mp4">
  </video>
  <figcaption><em>Video 2.</em> Attention-based retrieval along an unseen Humanoid rollout (Episode #226), from steady locomotion at \(t=194\) to an over-accelerated stumble and fall at \(t=863\).</figcaption>
</figure>

A similar pattern emerges in the higher-dimensional Humanoid. During steady locomotion, the retrieved snapshots match aspects of the query robot's forward lean, stance phase, and speed. As the robot begins to stumble, attention shifts toward states preceding falls in earlier episodes.

These visualizations suggest a useful way to think about value prediction: identify a representation in which past experiences with similar future returns can be retrieved. The physical similarities that emerge make this process unusually tangible.

This brings us back to the PPO critic. Through value regression, it also learns a representation of the state. **Does the critic organize states according to a similar notion of value-relevant similarity?** If so, studying TabPFN's retrieval patterns could help us understand which aspects of the physical state a critic learns to represent.

The current experiments do not establish a shared internal mechanism. The black curves in Figure 1 are individual realized returns rather than exact expected values, and agreement between predictions does not imply agreement between representations. Comparing the PPO critic's embeddings with TabPFN's retrieval patterns would be a natural next step.

There is also a practical question. PPO uses temporal value differences to estimate advantages, so accurate value prediction alone does not establish that a critic can guide policy improvement. This distinction is central to work such as [Decision-Aware Actor-Critic](https://arxiv.org/abs/2305.15249). Whether a frozen TabPFN can guide actor training throughout PPO remains open.

**Perhaps we can learn something about how RL critics work by studying a foundation model that was never trained to be one.**

## Possible implications

- **Long-horizon LLM agents:** Estimate an agent's probability of eventual success by retrieving similar intermediate states from past executions, helping it decide when to continue, backtrack, or explore alternatives.
- **Online RL:** Adapt a frozen critic to an evolving policy by refreshing its on-policy context, potentially reducing the difficulty of learning a moving value function.
- **Model predictive control:** Infer terminal value functions from past experience, allowing short-horizon optimization to account for long-term consequences.

## Citation

If you find this post or the accompanying experiments useful, please cite:

Feng, Jie. (2026). *What If Your RL Critic Came Pretrained?* Technical blog post. [https://jiefeng-cse.github.io/blog/what-if-your-rl-critic-came-pretrained/](https://jiefeng-cse.github.io/blog/what-if-your-rl-critic-came-pretrained/)

```bibtex
@misc{feng2026tabpfnvalue,
  author = {Feng, Jie},
  title  = {What If Your {RL} Critic Came Pretrained?},
  year   = {2026},
  month  = dec,
  howpublished = {Technical blog post},
  url    = {https://jiefeng-cse.github.io/blog/what-if-your-rl-critic-came-pretrained/}
}
```

<div class="lang-split" hidden></div>

在 PPO 等同策略（on-policy）Actor-Critic 方法中，一个核心难点在于 Critic 追逐的是一个不断移动的目标。随着策略（Actor）持续改进，其对应的价值函数 $$V^\pi$$ 也在不断变化，Critic 必须始终紧跟其后。

这一点比表面上看起来更为关键。[ICML 2025 的一项近期工作](https://proceedings.mlr.press/v267/wang25em.html)表明，仅仅改善价值估计本身，就能让最基础的策略梯度（Vanilla Policy Gradient）在多个连续控制任务上达到与 PPO 相当的表现。学好一个 Critic，本身就是学好策略的重要一环。

**如果让 Critic 适应一个新策略，只需要替换它的上下文（context）呢？**

我用开源权重的[表格基础模型（Tabular Foundation Models）](https://www.nature.com/articles/s41586-024-08328-6)做了一个简单的实验：给定某个策略采集的几千组“状态—回报”样本，在不做任何梯度更新的情况下，模型能否在未见过的新轨迹上估计状态价值？

![Running value trajectories](/images/blog/rl-value-tabfm/fig6_running_value_trajectories_crash_vs_survive.png)

*图 1. Hopper、Ant 和 Humanoid 未见轨迹上的逐时刻价值预测。黑色：实际折扣回报（return-to-go）；橙色：训练得到的 PPO Critic；紫色与绿色：参数冻结的 TabPFN v2 与 KumoTabular。*

仔细观察 Ant 的曲线：TabPFN v2 与 PPO Critic 捕捉到了非常相似的局部波峰与波谷——即便在两者同时偏离单条轨迹实际回报的区间也是如此。一个通用的表格基础模型，似乎在未经过任何强化学习训练的情况下，恢复出了与经历数百万步环境交互训练的 Critic 高度相似的价值结构。

[代码与实验已开源至 GitHub](https://github.com/JieFeng-cse/tabpfn-value)。

## 将价值估计视为上下文回归

对于一个固定策略，价值估计本质上是一个回归问题：

$$
V^\pi(s_t)=\mathbb E_\pi[G_t\mid s_t],
\qquad G_t=\sum_{k=t}^{T-1}\gamma^{k-t}r_k.
$$

对于每个选定的 PPO 检查点（checkpoint），我先冻结策略并采集两组独立轨迹：200 条作为上下文，50 条用于评估。从上下文轨迹中采样 3,000 个时间步，每个时间步构成回归表格中的一行：

- **输入：** $$w_t$$，由当前运动学状态以及过去 16 步因果历史窗口提取的特征组成，包括有限差分、滑动均值、躯干朝向与稳定性裕度等。
- **目标：** $$G_t$$，由该条轨迹后续实际奖励计算得到的折扣回报（discounted return-to-go）。

给定这张带标签的上下文表格 $$\mathcal D_\pi$$，我让 TabPFN 对同一策略下未见评估轨迹的每个时间步预测其折扣回报：

$$
\hat V_t=\operatorname{TabPFN}(w_t\mid\mathcal D_\pi).
$$

查询样本的特征仅包含当前与过去的状态，TabPFN 完全无法访问查询轨迹的奖励、动作或未来状态。将预测结果随时间展开，便得到图 1 中的紫色曲线；黑色曲线则是在 $$\gamma=0.99$$ 下由评估轨迹实际奖励计算出的真实折扣回报（在可行时将轨迹延长至 1,500 步以减小截断效应）。

**要评估另一个策略，只需替换这张上下文表格。** 这一思路也与此前关于[策略条件价值函数（policy-conditioned value functions）](https://arxiv.org/abs/2010.09536)和[上下文时序差分学习（in-context TD learning）](https://arxiv.org/abs/2405.13861)的研究自然呼应。

## Critic 究竟在学什么？

相比绝对预测误差本身，表格基础模型与 PPO Critic 之间的高度相似性更让我感兴趣：一个从未针对强化学习训练过的模型，为什么能恢复出如此相似的价值变化规律？

去年夏天在 Amazon 实习期间，我参与了表格基础模型的训练与机理研究，我们计划近期分享关于其学习机制的发现。[Biloš 等人（2026）](https://arxiv.org/abs/2605.21288)与 [Shaheen 等人（2026）](https://arxiv.org/abs/2608.17957)的最新研究也指向了一种基于<strong>表征学习与上下文检索</strong>（representation learning and retrieval）的机制。

从这个角度审视价值估计格外有意思。两个机器人状态在原始坐标上可能相差甚远，却拥有相似的未来回报前景。姿态、速度与步态统计量等特征有助于显式暴露这些相似性；然而在 Ant 上，即便只输入单步瞬时状态、去掉手工构造的历史窗口特征，TabPFN 依然能取得几乎相同的整体预测精度。这引出了一个问题：模型自身究竟能构建出多少与价值相关的状态表征？

为了探索这一点，我记录了 TabPFN 与 [KumoTabular](https://huggingface.co/nvidia/Kumo-Tabular) 在未见轨迹每个时间步上对 3,000 个上下文状态的跨行注意力权重（cross-row attention）。对上下文回报做最简单的注意力加权平均：

$$
\tilde V_t=\sum_i \alpha_{t,i}G_i,
$$

在测试的 Ant 状态上就能与两个模型的最终预测高度吻合——在最后的读出层中相关系数达到 $$r>0.99$$。相比之下，若使用 TabPFN 第一层的注意力做同样的计算，结果与最终预测呈负相关。这种一致性是在深层网络中逐步涌现出来的。

那么模型究竟检索出了什么？由于每一个上下文样本都对应一个真实的物理状态，我们可以把获得最高与最低注意力的历史机器人快照还原出来，与当前查询轨迹并排可视化。

<figure class="post-video">
  <video controls autoplay loop muted playsinline preload="metadata">
    <source src="/images/blog/rl-value-tabfm/video1_ant_multimodel_attention_rollout.mp4" type="video/mp4">
  </video>
  <figcaption><em>视频 1.</em> Ant 未见轨迹（Episode #222）上的注意力检索。左侧：实时查询轨迹；中间：TabPFN 与 KumoTabular 从 200 条上下文轨迹中检索出的最高注意力历史快照；右侧：注意力接近于零的上下文快照。</figcaption>
</figure>

**注意观察 Ant 摔倒时的变化。** 在 $$t=247$$ 正常直立奔跑时，两个模型都关注过往不同轨迹中同样高速直立奔跑的状态，并对静止或翻转状态赋予接近于零的权重。到 $$t\approx590$$ 附近，Ant 绊到一条腿并翻倒在地面上，两个模型的注意力随之转向早期轨迹中同样摔倒在地的机器人——随着检索样本的回报大幅降低，预测价值也同步下跌。

一个值得注意的细节是：TabPFN 检索低回报翻转状态的锐利程度并不亚于 KumoTabular，但它的最终价值预测却停留在更高的平台上。这一差异主要来自其分段输出头（piecewise output head），而非相关物理状态检索本身的失效。

<figure class="post-video">
  <video controls autoplay loop muted playsinline preload="metadata">
    <source src="/images/blog/rl-value-tabfm/video2_humanoid_multimodel_attention_rollout.mp4" type="video/mp4">
  </video>
  <figcaption><em>视频 2.</em> Humanoid 未见轨迹（Episode #226）上的注意力检索：从 \(t=194\) 的稳定行进到 \(t=863\) 加速过度后的失衡摔倒。</figcaption>
</figure>

类似的规律也出现在更高维的 Humanoid 中。在稳定行进阶段，检索出的快照在身体前倾角度、支撑相位与行进速度等方面与查询机器人相吻合；而当机器人开始踉跄失衡时，注意力则转向早期轨迹中摔倒前的状态。

这些可视化提供了一种思考价值预测的有益视角：**找到一种状态表征，使得拥有相似未来回报的历史经验能够被有效检索出来。** 画面中浮现出的物理姿态相似性，让这一过程变得格外直观可感。

这也让我们重新回到 PPO Critic。通过价值回归训练，Critic 同样学习着一种状态表征。**它是否也在按照类似的“价值相关相似性”来组织状态空间？** 如果是这样，研究 TabPFN 的检索模式或许能帮助我们理解：一个 Critic 究竟学会了表征物理状态中的哪些方面。

目前的实验还不能证明两者共享相同的内部机制。图 1 中的黑色曲线是单条轨迹的实际回报而非严格的期望价值，预测结果的一致性也并不意味着表征的一致性。将 PPO Critic 的隐层表征与 TabPFN 的检索结构进行对比，会是顺理成章的下一步。

此外还有一个现实问题。PPO 使用相邻时刻的价值差分来估计优势函数（advantage），因此单凭准确的价值预测并不足以说明一个 Critic 能够有效指导策略提升。这一区分正是 [Decision-Aware Actor-Critic](https://arxiv.org/abs/2305.15249) 等工作的核心。一个冻结的 TabPFN 能否在 PPO 全程训练中引导 Actor 学习，仍然是一个开放问题。

**也许，通过研究一个从未被当作强化学习 Critic 训练过的基础模型，我们反而能对 RL Critic 的工作原理有所启发。**

## 潜在启示

- **长程 LLM 智能体（Long-horizon LLM agents）：** 通过从过往执行轨迹中检索相似的中间状态来估计智能体最终成功的概率，从而辅助其决定何时继续推进、回溯或探索替代路径。
- **在线强化学习（Online RL）：** 通过刷新同策略（on-policy）上下文让冻结的 Critic 适应不断演化的策略，从而有望缓解学习非平稳价值函数的难度。
- **模型预测控制（Model Predictive Control）：** 从过往经验中推断终端价值函数，使短视距优化能够兼顾长期后果。

## 引用

如果这篇博客或相关实验对你有帮助，欢迎引用：

Feng, Jie. (2026). *What If Your RL Critic Came Pretrained?* Technical blog post. [https://jiefeng-cse.github.io/blog/what-if-your-rl-critic-came-pretrained/](https://jiefeng-cse.github.io/blog/what-if-your-rl-critic-came-pretrained/)

```bibtex
@misc{feng2026tabpfnvalue,
  author = {Feng, Jie},
  title  = {What If Your {RL} Critic Came Pretrained?},
  year   = {2026},
  month  = dec,
  howpublished = {Technical blog post},
  url    = {https://jiefeng-cse.github.io/blog/what-if-your-rl-critic-came-pretrained/}
}
```
