---
layout: blog_post
title: "What Does a Power Grid Foundation Model Learn?"
date: 2026-12-17
permalink: /blog/what-does-a-power-grid-foundation-model-learn/
summary: "GridSFM learns a representation of system loading that transfers across power grids. Its dispatch predictions change much more when transmission limits are shuffled than when line impedances are shuffled."
image: /images/blog/power-grid-foundation-model/representation_of_unseen_french_grid.png
---

<aside style="background: #f3f4f6; color: #24272b; padding: 16px 20px; margin: 0 0 24px; border-radius: 8px;">
  <strong>TL;DR</strong>
  <p style="margin: 6px 0 0;">GridSFM learns <strong>physically meaningful representations of power grids</strong> at multiple scales, capturing local demand, generator operating patterns, and system-wide loading. Its representation of system loading can transfer to previously unseen networks.</p>
  <p style="margin: 10px 0 0;"><strong>Generalization remains uneven.</strong> GridSFM’s dispatch predictions changed substantially when generation costs or transmission limits were shuffled, but very little when line impedances were shuffled. The model also struggled to predict which generators should adjust their output after a line outage.</p>
</aside>

The cheapest power plant cannot always supply the next megawatt of demand. On a hot afternoon, for example, a city may need electricity from an expensive local plant even when a cheaper, more distant plant has spare capacity. The transmission lines into the city may already be carrying as much power as they safely can.

The allocation of generation among power plants is called *dispatch*. Finding the lowest-cost dispatch that meets demand while satisfying the electrical constraints of the network is the **alternating current optimal power flow (AC-OPF)** problem.

At each connection point, or *bus*, incoming power and local generation must balance outgoing power and local consumption. The solution must also respect voltage bounds, generator operating limits and transmission line ratings.

## What should transfer from one grid to another?

Power grids share a common set of physical laws. An important question for foundation models is whether pretraining allows them to learn representations of these physical relationships that generalize across networks.

[GridSFM](https://github.com/microsoft/gridSFM) provides a way to study this idea. Bhan and colleagues pretrained this graph transformer on 54 grids ranging from 500 to 4,000 buses. It predicts generator outputs and voltages in a single forward pass. A numerical solver can use these predictions as a *warm start*, an initial estimate that can reduce the number of iterations needed to find a feasible, locally optimal solution.

In their [paper](https://arxiv.org/abs/2609.30173), Bhan and colleagues evaluated how accurately GridSFM predicts solutions on unfamiliar grids and how much additional training helps. I used their released models to investigate **which physical properties GridSFM learns to represent across networks and how those representations influence dispatch predictions**.

Consider the transmission lines serving the city. Each line has a limit on how much power it can carry. How power divides among the available paths depends in part on their electrical impedance. How much does GridSFM rely on each of these properties when deciding which plant should supply the city?

## Inside GridSFM

GridSFM combines information about individual components with a summary of the entire network to predict each generator’s output. This distinction provides a way to study what the model learns at different scales, from demand at a single bus to the total demand that all generators must meet.

The model represents the grid as a graph and assigns each bus, generator and other component a 128-dimensional vector called an *embedding*. Over eight rounds, GridSFM updates these embeddings using information from connected components and others of the same type. The final prediction layer, or *readout*, combines each generator’s embedding with a shared 128-dimensional grid summary and eight statistics calculated directly from the inputs.

How does GridSFM combine information about the grid as a whole with what it knows about each generator to predict which units will supply additional demand?

As a first step, I examined how individual generator predictions changed as demand rose across a 500-bus grid. I scaled all loads uniformly from 70% to 110% of their original values, keeping network topology and generator costs fixed. At each demand level, I compared GridSFM’s predictions with solutions from Ipopt, a numerical optimization solver.

![Predicted and reference output for six generators as demand rises from 70% to 110% of its starting value.](/images/blog/power-grid-foundation-model/fig1_demand_sweep.png)

*The six generators whose output varied most in the Ipopt solutions. Circles show those solutions, solid lines show GridSFM's predictions and dashed lines mark each generator's upper limit.*

GridSFM captures much of the sequence in which generators increase output. Generator 1 increases output at lower demand levels and reaches its limit at about 90% of the original demand. Generator 5 increases output only at higher demand levels. At the high end, however, GridSFM underestimates the output of generators 5 and 6.

### What generator embeddings reveal

In the demand sweep, generator 1 reaches its upper limit while generator 5 still has room to increase output. **Does GridSFM encode where each generator operates within its output range?**

To investigate this, I tested whether a generator’s embedding could predict whether its output in the AC-OPF solution exceeded the midpoint of its operating range. For a unit capable of producing 50 to 250 MW, the threshold was 150 MW.

After each round of updates, I trained a linear classifier, or *linear probe*, on the generator embeddings. I tested it on generators excluded from the fit to see how easily it could identify units operating above their midpoint.

![Generator classification improves over eight processing rounds, with a larger gain for the trained model than for random weights.](/images/blog/power-grid-foundation-model/fig4_generators_sort.png)

*Panel (a) shows how the classifier's scores separate the two groups. Panel (b) measures how often a randomly chosen unit above its midpoint ranks ahead of one below its midpoint. This measure is called AUC. The heavy lines show the 500-bus grid. The dotted line shows the expanded feature set described below.*

On the 500-bus grid the classifier ranked the pair correctly 69% of the time before the first round and 96% after the eighth. With random model weights, the final figure was 77%.

The learned embeddings performed about as well as a manually constructed set of features on this task. Using the same held-out generators, logistic regression achieved an AUC of 0.865 with generator inputs alone. Adding bus characteristics, total demand, system loading and marginal cost at maximum output raised the AUC to 0.967, compared with 0.964 for the final generator embeddings.

A linear classifier could tell which generators were operating above the midpoint of their output range more reliably from the learned embeddings than from generator inputs alone.

### Local demand and network structure

Bus embeddings encode local demand after just one round of updates. Information about demand at neighboring buses emerges more gradually.

GridSFM represents each load as a separate node connected to a bus. The amount of electricity consumed at that bus is therefore absent from the bus’s initial features. On the 500-bus grid, 300 buses share the same input features, including voltage level, limits and bus type. They start with identical embeddings even though local demand varies across them.

To measure how much demand information reached each bus, I fitted a linear regression to estimate load in megawatts from bus embeddings. As with the generator probe, I evaluated the regression on components excluded from the fit.

![Initially identical bus embeddings separate after one round. A linear probe recovers local load earlier than neighboring load.](/images/blog/power-grid-foundation-model/fig3_buses_learn_surroundings.png)

*Panel (a) shows a two-dimensional projection of each bus’s 128-dimensional embedding using principal component analysis (PCA). Before round 1, all 300 points overlap. The magnified view shows the same buses after GridSFM updates their embeddings once. Darker points indicate higher local demand. Panel (b) shows how much of the variation in local and neighboring demand the regression explains on buses excluded from the fit.*

After the first update, buses with higher demand tend to cluster toward the lower left of panel (a), while those with lower demand tend to appear toward the upper right. This color gradient suggests that the embeddings now carry information about local demand.

Using the full 128-dimensional embeddings from round 1, the probe explained 94% of the variation in local demand. Information about neighboring loads emerged more gradually, reaching about 50% by the fifth round. The model also allows distant buses to exchange information directly through attention, so the timing alone cannot tell us which route the information took.

## A shared representation of system loading

The bus and generator embeddings capture information about individual components. GridSFM also learns a representation of the grid as a whole. Does it encode the same physical quantities in the same way across different networks?

One quantity that transfers across grids is *system loading*, the ratio of total demand to generating capacity. For example, 800 megawatts (MW) of demand corresponds to 80% loading on a grid with 1,000 MW of capacity and 40% on a grid with 2,000 MW.

GridSFM summarizes each operating condition as a 128-dimensional vector. I collected these vectors for 300 operating conditions on the 500-bus grid and applied principal component analysis (PCA). The first principal component identifies the direction along which the vectors vary most.

Projecting each grid summary $h$ onto this direction gives a single score $s$.

$$
s = w^\top(h-\mu) = \sum_{i=1}^{128} w_i(h_i-\mu_i).
$$

Here, $\mu$ is the mean of the 300 grid summaries, and $w$ is the unit vector along the first principal component. For each of the 128 values in a summary, I subtract its mean and multiply the difference by its corresponding weight in $w$. The score is the sum of these contributions.

The figure addresses two questions. Panels (a) and (b) show how pretraining changes the way GridSFM represents operating conditions on the 500-bus grid. Panel (c) tests whether the loading score derived from that grid also works on other networks.

![The first principal component accounts for 36% of variance with random weights and 97% after pretraining. The pretrained score rises with system loading on all three grids.](/images/blog/power-grid-foundation-model/fig5_demand_dial.png)

*In (a) and (b), each dot represents one of 300 solved cases on the 500-bus grid. Darker dots indicate higher system loading. Orange crosses mark 100 additional cases labeled infeasible. In (c), each color and symbol identifies a different grid.*

**What changes with pretraining?** I fitted PCA separately to the same 300 cases using a randomly initialized model (a) and the pretrained model (b). The horizontal axis in each panel shows the score along the first principal component (PC1). The vertical axis shows the second principal component (PC2), which captures the largest remaining variation perpendicular to PC1. I included PC2 to show how much the embeddings differ in a second direction. Only PC1 enters the loading score.

With random weights, PC1 accounts for 36% of the variation and PC2 accounts for 20%. After pretraining, **PC1 alone accounts for 97%**, while PC2 accounts for just 1%. The curve in (b) looks tall because the axes are scaled independently. The percentages indicate how much variation each axis captures.

The color gradient in (b) gives PC1 a physical interpretation. From left to right, the dots generally darken as system loading increases. The correlation between the PC1 score and loading was 0.98. PCA found this axis without using loading values. I used those values only to choose the sign of $w$ so that higher scores correspond to higher loading. I call this axis the *loading direction*.

**What do the orange crosses show?** A case is *infeasible* if no dispatch can meet demand while satisfying all AC-OPF constraints. For example, a grid may have enough generating capacity overall but lack the transmission capacity to deliver power where it is needed. I projected these 100 cases onto the axes after fitting PCA. Their loading ranged from about 86% to 96%, which helps explain why they cluster near the high-loading end of (b). They overlap with some solved cases, so a high loading score alone cannot establish infeasibility.

**Does the loading direction transfer?** Panel (c) takes the horizontal score from (b) and plots it on the vertical axis against actual system loading. I kept both $w$ and $\mu$ fixed at their 500-bus values. The score tracked loading on the 2,751-bus Texas grid, which was part of pretraining ($r = 0.99$), and on the 6,470-bus French grid, which GridSFM had never seen ($r = 1.00$ after rounding).

The score captures relative changes within each grid, but its absolute value depends on the network. At 75% loading, for example, the French grid has a higher score than the other two. Recovering an absolute loading percentage on a new grid therefore requires calibration.

## From representation to prediction

The PCA analysis showed that changes in system loading can be read from GridSFM’s grid summary. **Does GridSFM use that information to predict how much power each generator should produce?**

To answer that question, it helps to look at how GridSFM predicts a generator’s output. The final prediction layer receives the grid summary alongside the generator’s own embedding. It also receives several statistics calculated directly from the grid data, including the ratio of demand to generating capacity.

The model therefore has two sources of information about system loading. Even if it relied entirely on the explicit ratio, we could still recover the loading signal from the grid summary using PCA.

### Isolating the effect of the loading signal

If demand stayed the same but the grid summary indicated a heavier load, would GridSFM predict that generators should produce more power?

I first measured how GridSFM normally responds to a 10% increase in demand. For each case, I ran the full model twice, once at the original demand and once with every load increased by 10%. The change in predicted output for each generator gave me a reference pattern of increases and decreases.

I then returned to the original demand and repeated the final prediction step in two ways. In both tests, the generator embeddings and all eight input statistics, including the explicit loading ratio, kept their original values.

1. **Replace the entire grid summary.** I gave the prediction layer all 128 values from the higher-demand run. This tested how much of the reference pattern the grid summary alone could reproduce.
2. **Change only the loading score.** I started with the original summary and moved it along the loading direction until its score matched the higher-demand run. This preserved every other component of the original summary and tested how much of the effect came from that one direction.

To compare the two tests, I measured how far each set of predictions moved along the reference pattern. For example, suppose the full model raised one generator’s output by 20 MW and lowered another’s by 10 MW. If changing the summary produced changes of +10 MW and −5 MW, it would reproduce 50% of the response. This percentage measures agreement with the model’s own response to higher demand. It says nothing about whether those predictions match the optimal dispatch.

On the 500-bus grid, replacing the entire summary reproduced **56%** of the response on average. Changing only the loading score reproduced **55%**. By this measure, changing one component of the summary had almost the same effect as replacing all 128 values.

![Replacing the entire grid summary versus changing only its loading score reproduced 56% versus 55% of the response on the 500-bus grid, 79% versus 68% in Texas and 58% versus 57% in France.](/images/blog/power-grid-foundation-model/fig_intervention.png)

*The first two rows compare the two interventions described above. For comparison, I also replaced just the generator embeddings or just the eight input statistics with their higher-demand values. In the final row, I moved the summary the same distance as in the full swap, but in a random direction perpendicular to the loading direction. Each row is a separate experiment, so the percentages need not add to 100%.*

The two interventions also gave similar results in France (58% for the entire summary and 57% for the loading score). In Texas, replacing the entire summary reproduced more of the response (79%) than changing the loading score alone (68%). Moving the summary in a random direction reproduced less than 1% of the response on average in each grid.

For these interventions, I fitted the loading direction **separately on each grid**. The earlier analysis showed that a single direction tracked loading across grids. Whether that same direction also influences predictions on all three grids remains an open question.

### Correcting predictions after a generator outage

When a generator goes offline, demand stays the same, but the remaining generators must make up the lost power. The previous experiment showed that changing the loading score affects how much power GridSFM predicts each generator will supply. Could adjusting that score help GridSFM account for the loss of a generator?

In one simulation on the 500-bus grid, I took a generator producing 1,165 MW offline. I then solved AC-OPF again and compared the combined output of the remaining generators before and after the outage. In the new solution, those generators supplied **1,165 MW more** than before. GridSFM predicted an increase of only **384 MW**.

GridSFM underestimated the increase in all 22 outages on this grid for which I had AC-OPF solutions before and after the outage. Across those cases, the median increase in the remaining generators’ combined output was 1,151 MW in the AC-OPF solutions and 379 MW in GridSFM’s predictions.

The correction relies on a quantity we can estimate before solving AC-OPF. Together, the remaining generators must produce enough power to meet demand and cover transmission losses. That gives us a target for total generation, even though we still need the model to determine how much each generator should contribute.

For each grid, I used 200 separate solved cases to estimate average transmission losses as a fraction of demand and to fit the loading direction. For each outage, I then applied the following correction.

1. **Set the target.** I added estimated transmission losses to the known demand.
2. **Adjust the loading score.** Starting from GridSFM’s prediction after the outage, I raised the score if total predicted generation fell below the target and lowered it if generation exceeded the target.
3. **Recalculate generator outputs.** After each adjustment, I ran only the final prediction layer again. I repeated the adjustment until the predicted total matched the target, keeping the generator embeddings and model weights fixed.

Matching the total could still leave some generators producing too much and others too little. To check whether the correction improved the allocation, I compared each generator’s predicted output with its output in the post-outage AC-OPF solution. I summed the absolute errors in megawatts and divided by the sum of the absolute reference outputs. This way, errors at different plants could not cancel each other out.

The correction reduced this error in **43 of 46 simulated outages** across the 500-bus and Texas grids.

| Grid | Mean error before correction | Mean error after correction | Cases improved |
|---|---:|---:|---:|
| 500 buses | 5.5% | 3.5% | 22 of 22 |
| Texas | 2.4% | 1.9% | 21 of 24 |

In ordinary operation, the gains were much smaller. Across 100 undisturbed cases per grid, error fell from 3.94% to 3.76% on the 500-bus grid and stayed at 2.12% in Texas.

### What the correction tells us about dispatch

The correction addresses two aspects of dispatch. Demand and estimated transmission losses determine how much power the generators must supply together. GridSFM’s response to the loading score determines how that total is divided among them.

Suppose two plants must replace 100 MW after an outage. The AC-OPF solution calls for an 80 MW increase at plant A and a 20 MW increase at plant B. The model initially predicts no increase at either plant.

| Dispatch | Increase at plant A | Increase at plant B | Total absolute error |
|---|---:|---:|---:|
| AC-OPF solution | 80 MW | 20 MW | 0 MW |
| Initial prediction | 0 MW | 0 MW | 100 MW |
| Equal split | 50 MW | 50 MW | 60 MW |

Splitting the 100 MW equally restores power balance. Plant A still supplies 30 MW too little and plant B supplies 30 MW too much. Those errors add up to 60 MW. The error has fallen by 40% even though the rule makes no distinction between the two plants.

The same ambiguity applies to the 43 outages where adjusting the loading score reduced prediction error. The experiment compared GridSFM’s corrected predictions with its original predictions. It did not compare two ways of distributing the same amount of replacement power.

That leaves an open question. **Once the total shortfall is covered, does GridSFM’s learned representation help identify which generators should supply more of the replacement power?**

## Which inputs influence GridSFM’s dispatch predictions?

Knowing how much power the grid needs still leaves many ways to divide generation among plants. To see which inputs influence that choice, I tested how much GridSFM’s predictions changed when I reassigned one group of input values at a time. **Shuffling line impedances had the smallest effect on predicted dispatch on every grid.**

For the impedance test, I shuffled impedances among transmission lines, keeping each resistance and reactance pair together. I did the same separately for transformers. The network connections, transmission limits, generator costs and demand stayed fixed. In the other tests, I shuffled cost curves among generators, reassigned transmission limits, or redistributed demand among existing load locations while preserving total demand.

For each case, I added up the absolute changes in predicted output across generators and divided by the sum of their absolute outputs before the shuffle. If one generator increased output by 50 MW and another decreased it by 50 MW, both changes counted. The table reports the average over 100 operating conditions per grid.

| Input shuffled | 500-bus grid | Texas | France |
|---|---:|---:|---:|
| Generator cost curves | 32.1% | 29.8% | 39.4% |
| Transmission limits | 28.0% | 11.0% | 19.5% |
| Demand at each location | 6.9% | 7.0% | 4.5% |
| Line and transformer impedances | 2.8% | 0.7% | 1.0% |

The difference between the two transmission tests was especially clear in Texas. Shuffling transmission limits changed predicted dispatch by 11.0% on average. Shuffling impedances changed it by only 0.7%. Across all three grids, GridSFM’s predictions were much less sensitive to where impedances were assigned than to where limits were assigned.

These percentages measure how much GridSFM changed its predictions. I did not solve AC-OPF again for the shuffled inputs, so the experiment alone cannot establish how much dispatch *should* have changed.

## Where generalization falls short

The strong response to generator costs raises a further question. When a particular plant becomes more expensive to run, does GridSFM correctly identify which other plants should take over? Answering that question requires comparing the model’s response with a new AC-OPF solution.

### How dispatch responds to demand, costs and network topology

I evaluated GridSFM’s original predictions without the loading correction. Across all three grids, the model captured the pattern of increases and decreases in generator output most reliably when demand changed uniformly. Agreement with the AC-OPF solution was weaker after a generator cost increase and weakest after a line outage.

To compare these responses, I changed one condition at a time and calculated the change in each generator’s output using both GridSFM and Ipopt. The correlation between the two sets of changes measures agreement on which generators increase or decrease output. A value near 1 indicates close agreement, while a value near zero indicates little linear agreement.

| Change | 500 buses | Texas, 2,751 buses | France, 6,470 buses |
|---|---:|---:|---:|
| Demand fell 10% everywhere | 0.89 (25) | 0.93 (24) | 0.81 (24) |
| Demand rose 5% everywhere | 0.85 (20) | 0.93 (21) | 0.74 (16) |
| Demand rose 50% in one area | 0.72 (20) | 0.80 (18) | — (0) |
| A large generator went offline | 0.71 (22) | 0.79 (24) | 0.41 (24) |
| That generator's cost tripled | 0.36 (25) | 0.08 (24) | 0.16 (24) |
| The line carrying the most power went offline | −0.18 (10) | 0.02 (23) | 0.10 (24) |
| A randomly selected line went offline | 0.06 (25) | 0.01 (24) | −0.02 (23) |

*Each entry gives the median correlation and, in parentheses, the number of cases with reference solutions before and after the change. I started with 25 cases per grid. For the generator tests, I chose the highest-output unit away from the grid's reference bus and measured the response of the other units. I only removed lines that left the network connected.*

On the Texas grid, the median correlation was **0.93** when demand rose by 5%. It fell to **0.08** when the cost of a large generator tripled and **0.02** when the busiest eligible transmission line went offline. The same ordering held on the other two grids.

Familiarity with the network alone did not explain this pattern. GridSFM predicted the response to a 5% demand increase on the unseen French grid more accurately by this measure than it predicted the response to a line outage on either grid seen during training.

A low correlation does not establish that the model ignored a change. It could have responded strongly but assigned the increases and decreases to the wrong generators. Sample size also matters. Only 10 cases contributed to the −0.18 correlation on the 500-bus grid, too few to conclude that the model systematically reversed the response.

### A local demand increase reveals an error in magnitude

Even a high correlation can conceal a large error in megawatts. The bus embeddings showed that GridSFM captures local demand quickly. To see how accurately that information translates into dispatch, I increased demand by 50% at the largest load and at all loads within two network connections of it.

![Changes in bus embeddings spread across the network, while predicted increases in generator output fall short of the reference.](/images/blog/power-grid-foundation-model/fig6_local_demand_jump.png)

*The orange circle marks the area where demand rose. Darker dots show larger changes in bus embeddings. The bars compare the 12 generators with the largest output increases in the reference solution.*

In this example, **GridSFM predicted only a third of the combined increase** for the 12 generators in the chart. By the eighth round, embeddings had changed across the network, and the correlation between predicted and reference changes across generators was 0.86. The model largely captured the pattern of the response while underestimating its magnitude.

### Generalization to a 10,000-bus grid

The loading signal itself also varied in strength across networks. On the 10,000-bus grid, the pretrained model encoded loading much less clearly than on the three grids examined earlier. Fine-tuning on just 100 solved examples strengthened the signal and improved dispatch predictions.

The test network, [ACTIVSg10k](https://electricgrids.engr.tamu.edu/electric-grid-test-cases/activsg10k/), is a synthetic grid based on the geography of the western United States. It has more than twice as many buses as the largest network in pretraining. Its equipment and operating conditions also differ, making it difficult to isolate the effect of network size.

As part of the [original paper](https://arxiv.org/pdf/2609.30173), Bhan and colleagues continued training GridSFM on 100 solved examples from this network. This is *fine-tuning*. Their training procedure included a power-flow calculation to account for how the predicted generator settings affect the rest of the grid.

The 100 examples represent different conditions on the same network. The authors' [scenario generator](https://github.com/lukebhan/gridsfm/blob/main/generate_finetune_dataset/config/activsg10k.yaml) scales demand to 80–110% of its base value, varies individual loads and reassigns some generator costs. Some cases also include offline generators, reduced line ratings or tighter voltage limits.

I compared the pretrained and fine-tuned models (`n0100` for the latter) on the same 300 cases from the authors’ [test set](https://huggingface.co/datasets/lukebhan/gridsfm). These included the paper’s 100 evaluation cases and 200 additional cases. I fitted a separate loading direction for each of the two [released models](https://huggingface.co/lukebhan/gridsfm).

![On ACTIVSg10k, grid embeddings cluster tightly before fine-tuning and spread out in order of loading afterward.](/images/blog/power-grid-foundation-model/fig7_ten_thousand_bus_dial.png)

*Each dot represents one test case. Darker dots indicate higher loading. I fitted the PCA axes separately for the two models and plotted both panels at the same scale.*

Fine-tuning improved both measures substantially. The correlation between the loading score and actual loading rose from **0.56 to 0.94**, while mean generator error fell from **33.5% to 6.2%**.

What remains unclear is how much of the accuracy gain came from the stronger loading signal. Repeating the readout intervention on both models would test whether fine-tuning increased the model’s reliance on that signal. A comparison with the same architecture trained from scratch on the 100 examples under the same training budget would help isolate the contribution of pretraining.

## What GridSFM learns and what remains open

**GridSFM learns physically meaningful representations at several scales.** Its embeddings capture where electricity is consumed, how individual generators operate within their limits, and how demand compares with the capacity of the grid as a whole. The system-wide measure of loading also carries over to an unfamiliar network, offering evidence that pretraining can produce reusable representations of grid operation.

The experiments also show why sensitivity and prediction accuracy need separate tests. GridSFM’s dispatch predictions changed little when line impedances were shuffled, even though impedance helps determine how power flows through the network. Generator costs had a much stronger influence on predictions, yet when one plant’s cost increased, the predicted changes in generator output agreed only weakly with the AC-OPF solutions. The same difficulty appeared after transmission line outages, even on familiar grids.

For a power grid foundation model, generalization requires both recognizing what different networks have in common and accounting for the local constraints that make their optimal dispatches differ. That challenge has implications for how we represent a grid, design the model and choose its training examples.

### How should power grids be represented for foundation model training?

The challenge in designing a common data format for power grids is to make operating conditions comparable across networks while preserving the physical details that matter for dispatch. Each operating snapshot needs to link demand, generation and equipment status to the buses and lines of the underlying network.

GridSFM’s weak response to changes in line impedance illustrates why the design of these inputs deserves attention. Including a physical parameter in the training data does not guarantee that the model will learn how it affects power flow.

Data representation and model architecture are closely related. Does learning these relationships require a graph neural network, or could a general-purpose transformer generalize just as well given a suitable representation of the grid?

### Can more diverse training scenarios improve generalization?

A model can see thousands of demand snapshots on the same grid without ever seeing how dispatch changes when a transmission line goes offline. For a foundation model expected to work on unfamiliar networks, **the range of scenarios covered during pretraining may matter as much as the number of examples**.

[TabPFN](https://arxiv.org/abs/2207.01848) offers a useful precedent. Its authors generated synthetic datasets from many different underlying relationships and trained a single model to make predictions on new tabular datasets. Large language models such as [GPT-3](https://arxiv.org/abs/2005.14165) draw on a different source of diversity, learning from web pages, books and other texts. Both approaches expose a model to a wide range of contexts during pretraining.

For power grids, simulation lets us choose which kinds of variation the model encounters. A training set could combine models of real networks with randomly generated grids, varying line connections, impedances, transmission limits and generator costs. Solving AC-OPF for each feasible scenario would show the model how those differences affect dispatch.

Consider two networks with the same demand and generating capacity. Removing a line might have little effect on one network but force a large shift in generation on the other. Seeing both outcomes across many topologies could help a model learn when a line matters and why. The test would be whether it predicts those shifts more accurately on grids it has never seen.

### Beyond optimal dispatch

A broader test of a power grid foundation model is whether its representations can support tasks beyond AC-OPF. Bus embeddings, for example, could serve as inputs to a model that ranks buses by their probability of losing service over the next hour. Estimating that probability would require outage records and information about operating conditions leading up to each event. The dispatch experiments leave that capability untested.

A useful measure of transfer would be how many local outage records a model pretrained on dispatch needs to match the accuracy of a model trained from scratch.

GridSFM marks an important early step toward foundation models for power systems. By training a single model across dozens of networks and making it available for others to study, Bhan and colleagues have made it possible to investigate what a model learns from one grid that it can apply to another.

The prospect I find most exciting is what these models might teach us in return. By comparing how different networks respond to similar disruptions, we may discover patterns that are difficult to see when studying one grid at a time. In doing so, we may come to better understand the electric grid, one of the largest and most complex systems humans have ever built.

## Citation

Feng, Jie. (2026). *What Does a Power Grid Foundation Model Learn?* Technical blog post. [https://jiefeng-cse.github.io/blog/what-does-a-power-grid-foundation-model-learn/](https://jiefeng-cse.github.io/blog/what-does-a-power-grid-foundation-model-learn/)

```bibtex
@misc{feng2026gridsfminside,
  author = {Feng, Jie},
  title  = {What Does a Power Grid Foundation Model Learn?},
  year   = {2026},
  month  = dec,
  howpublished = {Technical blog post},
  url    = {https://jiefeng-cse.github.io/blog/what-does-a-power-grid-foundation-model-learn/}
}
```
