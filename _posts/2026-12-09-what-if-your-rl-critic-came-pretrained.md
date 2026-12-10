---
layout: blog_post
title: "What If Your RL Critic Came Pretrained?"
date: 2026-12-09
permalink: /blog/what-if-your-rl-critic-came-pretrained/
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
