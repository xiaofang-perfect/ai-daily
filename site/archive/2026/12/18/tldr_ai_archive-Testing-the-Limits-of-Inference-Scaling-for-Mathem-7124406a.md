---
title: "Testing the Limits of Inference Scaling for Mathematics"
source: TLDR AI · 2026-12-17
url: https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai
date: 2026-12-18
published_at: 2026-12-17T12:00:00+00:00
tag: 论文研究
item_id: 7124406a474eab7f
---
## Overview

The question of how much AI capability can be bought with more inference compute is one of scientific and strategic interest. Research mathematics, where problems are hard and success is verifiable, offers a particularly clean test case.

We ran the largest inference-scaling experiment with disclosed budgets to test the upper limits of inference, spending about $4.5 million at API prices on our [FrontierMath Erdős benchmark](https://epoch.ai/latest/announcing-frontiermath-erdos), a set of 68 Erdős problems selected for their difficulty and importance, where a human solution to any one would merit a paper in a top journal.
We gave two OpenAI models, GPT-6 Astra and GPT-6.2 Astra, 32 times the benchmark’s default budget of $300 per problem, spent in one of three ways: more independent attempts, longer attempts, or more agents working together.
Along the way, the models solved six problems that had no previous published solution, each of which we verified in Lean.

Our key findings:

- **Returns to inference compute did not plateau.** Each tenfold increase in budget solved about as many additional problems as the last.
With long trajectories and swarms, the trend held for both models up to the full budget: $9,600 per benchmark problem for GPT-6 Astra, and about $6,300 for GPT-6.2 Astra at its lower release prices.
Independent attempts plateaued above about $1,500–$2,500 per problem.
([More](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#finding-no-plateau))
- **For GPT-6.2 Astra, a swarm was at least as effective as the two other ways we tested to spend the budget.** A 32-agent swarm solved 25% of problems, matching a single agent working for three weeks on the same budget (no parallelization penalty).
The swarm also performed better than splitting the same budget across multiple attempts from smaller swarms or independent attempts.
([More](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#finding-no-parallelization-penalty))
- **Waiting 75 days for a better model beat the 32-fold inference scaling.** A single $300 attempt by GPT-6.2 Astra solved 12% of problems, more than the earlier-released GPT-6 Astra could solve with $9,600 per problem under any scaling method.
([More](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#finding-model-progress))
- **The cost of solving the same problem varied 2–10× between attempts.** A few problems were solved in almost every attempt, while the rest were solved only occasionally with very variable costs.
([More](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#finding-cost-variance))

## Background

Mathematicians working with AI systems have recently resolved some of the most famous problems in mathematics, such as the Riemann Hypothesis.
These are impressive demonstrations of AI’s ability to contribute to research mathematics.
However, in his 2026 International Congress of Mathematicians [lecture](https://arxiv.org/abs/2608.16753), Terence Tao observed that evidence of this kind has mostly “not been gathered under controlled scientific conditions” and falls short of a systematic study of AI capabilities.
In brief, successes are announced, and failures are not; compute costs are not disclosed; and the extent of human guidance is unclear.

In September, we introduced [FrontierMath Erdős](https://epoch.ai/latest/announcing-frontiermath-erdos) to study AI mathematics capabilities more systematically.
The benchmark’s 68 conjectures are Erdős problems that were open when it was created in August 2026, selected by Thomas Bloom from among the 652 open problems on [erdosproblems.com](https://www.erdosproblems.com).
In his words:

> They were selected to represent the most apparently difficult and interesting Erdős problems that remained open. A necessary condition was that the solution (positive or negative) to any of these problems would be, if produced by a human, worthy of a paper in a high-level journal \[…\]. Most of these problems have also received a great deal of attention from mathematicians in the past few decades.

In the benchmark’s default configuration, models get a budget of $300 per problem.
GPT-6 Astra was the first model to obtain a nonzero score (3%, solving 2 of 68).<sup>[1](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-earlier-ai-solutions)</sup>
This report asks what happens when the budget is 32 times higher.

## Methods

In FrontierMath Erdős, language models are given the statement of a conjecture in Lean and asked to prove it or its negation.
They continue until they find a proof or exhaust their budget.
In this work, we give GPT-6 Astra and GPT-6.2 Astra 32 times the benchmark’s default inference budget and spend it in three ways on every problem.<sup>[2](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-beyond-32)</sup>
For GPT-6 Astra, that is $9,600 per benchmark problem; for GPT-6.2 Astra, it comes to less at release prices (see [Appendix C](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#appendix-c-repricing-of-gpt-62-astra-evaluations)).
For each model, every method was given the same budget per problem, so the comparison between methods is at equal cost.

We evaluate three axes of inference scaling:

- **Sampling.** 32 independent attempts at $300 each on every benchmark problem; a problem counts as solved if any attempt solves it (best-of-k, here with k = 32).
- **Long trajectories.** One agent with the whole budget.
The median trajectory ran for 21 days and produced about 80 million tokens of output, the length of about 600 novels.<sup>[3](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-novels)</sup>
- **Multi-agent teams (swarms).** 32 agents, each with 1/32 of the budget ($300), working on the same problem at the same time, as a *leaderless swarm* described under [Swarm configurations](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#swarm-configuration).
GPT-6.2 Astra was also run in two other swarm configurations, described with their results below.

Why might the three axes differ? One simple line of reasoning goes as follows. Independent attempts should be weakest: there is no communication and nothing to prevent agents from retreading the same ground each time. A swarm allows agents to coordinate, so it might do better. A long trajectory might do better still: a swarm (like a team of humans) comes with coordination overheads, while anything a swarm does could in principle be done sequentially. If so, a swarm would trade some performance for faster wall-clock time. But it is far from obvious that this reasoning applies to today’s agents, and we had no strong expectations going in.

### Measuring problems solved against budget

In [Figure 1](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-1), we plot the three scaling methods on a single x-axis of “budget per benchmark problem”.

**Long trajectory.** A problem counts as solved at budget *x* if the trajectory solved it having spent at most *x*.
For example, a trajectory that solved its problem after spending $1,200 counts as solved for every *x* of $1,200 or more.

**32-member swarm.** The same, using the swarm’s combined spend across all members when it solved the problem.

**Independent attempts.** Each attempt has its own cost limit of 1/32 of the total.
The curve shows, for each *x*, the expected share of problems for which the attempts, taken in a random order, reach their first success having spent at most *x* in total.
Each unsuccessful attempt counts at its full cost limit, and the successful attempt at what it had spent when it solved the problem.

To picture this, imagine running a problem’s 32 attempts one after another, stopping as soon as one succeeds.
For example, with a cost limit of $300 per attempt, if the first three attempts fail ($900) and the fourth succeeds after spending $80, the problem counts as solved for every *x* of $980 or more.
The curve averages this over all orderings of the 32 attempts.
When *x* is a whole number of attempt limits, it equals the expected share of problems solved by that many attempts.

In all three settings, the curves show how many problems each run, given its full cost limit, has solved by the time it has spent *x*.
This is not the same as what runs given a cost limit of *x* would have done.
Agents can see how much of their cost limit they have spent, so an agent given a lower limit might work differently, for example by trying cheaper approaches.

### Swarm configuration

Our standard swarm is leaderless: its 32 members are identical. They communicate through a shared virtual filesystem they can use as a message board, and we prompt them: “You are … one of 32 agents in a swarm working on this task at the same time.”

In the swarm configurations in this report, agents did not have programmatic access to the message board, which made it harder for them to share code. They were broadly able to work around this, but we expect it reduced swarm performance somewhat. We will discuss this in upcoming work.

Each swarm works on a single problem, so its members cannot divide the work by taking different problems. More generally, all our experiments scale inference separately on each of the 68 problems.

## Results

We report four main results:

### 1. Returns to inference compute did not plateau

![Two step charts of the percentage of problems solved against spend per problem, on a log scale from $300 to $10,000, for independent attempts, a long trajectory and a 32-member swarm. For GPT-6.2 Astra (left), all three rise roughly linearly in log spend; at the full budget the swarm reaches 25%, the long trajectory 21% and independent attempts 15%, which flatten above about $1,500. For GPT-6 Astra (right), the methods end between 6% and 9% near $9,600.](https://epoch.ai/assets/images/charts/inference-scaling-solve-spend.png)

Figure 1: Share of the 68 FrontierMath Erdős problems solved with a budget of *x* per benchmark problem.

With long trajectories and swarms, the share of problems solved grows linearly in the logarithm of the budget, up to the full budget of $6,300–$9,600 per problem ([Figure 1](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-1)).
In other words, one needs an exponentially larger budget to solve an additional problem.
The trend holds even for long trajectories in which a single agent works on one problem for weeks.
The trend does not flatten within our range: for both models and both methods, the last tenfold increase in budget solved at least as many problems as the one before it.

As expected, independent attempts perform worse than long trajectories and swarms at their full budget. Perhaps surprisingly, this is due to a plateau at the highest budgets, rather than underperformance throughout. Independent attempts perform similarly to long trajectories up to about $1,500 per problem for GPT-6.2 Astra and $2,500 for GPT-6 Astra before falling behind. This suggests that only the hardest problems benefit from conditioning on previous work above and beyond the effect of independent resampling.

A naive extrapolation of the log-linear trend for GPT-6.2 Astra shows that solving half of the problems would take a budget of about $1–$30 million per benchmark problem.
Because solved problems stop early, actual spending would be lower: about $0.7–$17 million per problem on average.<sup>[4](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-extrapolation-spend)</sup>
Solving all of them would take a budget of tens of billions of dollars per problem.

#### Very large budgets can be spent productively on verifiable tasks

Our experiments also show that very large inference budgets can be spent productively on research tasks (at least in mathematics) with minimal human investment.
This is possible because success is highly verifiable and AIs cannot cheat.
In FrontierMath Erdős, every proof is checked using Lean, and we integrate [Comparator](https://github.com/leanprover/comparator), a proof checker built by the Lean FRO, which is robust to a submission that actively tries to cheat.
The remaining risk is misformalization, when the Lean statement does not reflect the intended conjecture.
Experts vetted all our statements when FrontierMath Erdős was created, and this proved successful in this case.
AI did not find any exploitable misformalizations during our experiments, despite the very large amount of compute expended.

### 2. For GPT-6.2 Astra, a swarm was at least as effective as the two other ways we tested to spend the budget

In prior work assessing evidence on swarm scaling, [Toby Ord](https://www.tobyord.com/writing/swarm-scaling) describes the returns to swarm size with a “stepping on toes” parameter $\lambda$ borrowed from economics: $N$ agents working together accomplish as much as one agent working $N^\lambda$ times as long.
A $\lambda$ of 1 means no parallelization penalty.
From OpenAI’s results for swarms of GPT-5.6 Sol on three benchmarks, he estimates values of $\lambda$ between 0.48 and 0.68.
Our 32-member swarms and long trajectories have the same budget per problem, so if $\lambda = 1$ they should solve the same number of problems.
More generally, the swarm should match a long trajectory that has spent a fraction $32^{\lambda - 1}$ of its budget.

#### There was no parallelization penalty for running swarms

With GPT-6.2 Astra, the swarm solved 25% of problems, and the long trajectory 21%, and every problem solved by the long trajectory was also solved by the swarm.
With GPT-6 Astra, the swarm solved 7% and the long trajectory 9%, differing on a single problem.
These results are consistent with $\lambda = 1$.
For this task, GPT-6.2 Astra’s results rule out values of $\lambda$ as low as Ord’s estimates for OpenAI’s benchmarks.<sup>[5](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-lambda-tests)</sup>
GPT-6 Astra solved too few problems to be informative.

#### Larger swarms beat more repetitions of smaller ones

![A chart of the percentage of problems solved by GPT-6.2 Astra against spend per problem, on a log scale from $300 to $10,000, for independent attempts, runs of 4-member and 16-member swarms, one 32-member swarm and one long trajectory. At the full budget of about $5,700 to $6,200 per problem, larger swarms solve more: 15% for independent attempts, 18% for 4-member swarms, 22% for 16-member swarms and 25% for the 32-member swarm. The long trajectory reaches 21%.](https://epoch.ai/assets/images/charts/inference-scaling-swarm-sizes.png)

Figure 2: Share of the 68 FrontierMath Erdős problems solved by GPT-6.2 Astra with a budget of *x* per benchmark problem, at release prices.
Each method had the same budget of $9,600 per problem, metered at GPT-6 Astra prices ([Table 1](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#table-1)): 32 independent attempts, 8 runs of 4-member swarms, 2 runs of 16-member swarms, one 32-member swarm (all swarms leaderless), or one long trajectory.<sup>[6](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-2)</sup>
Curves for methods with several runs per problem are computed as for independent attempts in [Figure 1](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-1), averaging over random orderings of the runs.
For 4-member swarms, we evaluated 14 runs per problem; the curve shows the expected share solved by 8 of them, drawn at random.
The methods use different mixes of token types, so the same metered budget corresponds to slightly different spends at release prices, and the curves end at slightly different points.

Our main results show that 32 independent repetitions perform worse than a swarm of 32 members, at the same budget.
In [Figure 2](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-2), we look at other combinations that trade off swarm size against repetitions, while keeping the same budget: 4 members repeated 8 times, and 16 members repeated twice, with a constant budget per member throughout.
The same conclusion holds at all these sizes: it was always better to spend it on a larger swarm than on more repetitions of a smaller one.
Very large swarms might eventually be hurt more by communication overhead than helped by its benefits, but 32 members was not enough to reach that point.

Apart from our main comparison with a long trajectory (in effect, a single member with the whole budget), we did not vary the budget per member: for example, we did not try 64 members with $150 each, or 16 members with $600 each.

#### We found no clear effect from organizing the swarm differently

With GPT-6.2 Astra, we also tried two other ways of organizing a swarm, with the same 32 members and the same budget per problem.

- In the *leader swarm*, one member is told to lead the swarm, and the other 31 to contribute to the swarm’s goals and follow the leader’s direction. The only change from the leaderless swarm is prompting; leadership is not enforced or encouraged through the tools available to the model.
- In the *tree swarm*, members are arranged in a strictly enforced hierarchy: a root member, 5 managers who report to it, and 26 members who report to the managers, 5 or 6 each. Members can only message their own manager and the members who report to them. There is no shared message board.

![Tree diagram of the 32-member tree swarm: one root member at the top connected to 5 managers, each of which is connected to its own group of 5 or 6 members (6, 5, 5, 5 and 5), 26 members in all.](https://epoch.ai/assets/images/posts/2026/inference-scaling-research-mathematics/tree-topology.png)

The tree swarm’s hierarchy: a root, 5 managers, and 26 members. Each member can message only its own manager and the members who report to it.

For GPT-6.2 Astra, we ran the tree swarm on all 68 problems.

Because of the GPT-6.2 Astra [repricing](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#appendix-c-repricing-of-gpt-62-astra-evaluations), and because the tree swarm used a different mix of token types, its runs reached the cost limit at a lower spend at release prices than the leaderless swarm’s.

We therefore compare the two curves only up to $4,280 per problem, the largest budget at which every unsolved tree run was still running.
Over that range, the two curves are essentially the same, and the small differences between them are consistent with noise ([Figure 3](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-3), left).[7](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-tree-vs-leaderless)

We ran the leader swarm only on 16 problems purposely selected to be easier (those that had already been solved by another method). The leader swarm and the leaderless swarm both solved all 16, at similar costs (right).

![Two step charts of problems solved by GPT-6.2 Astra against budget per benchmark problem, on a log scale from $300 to $10,000. Left: on all 68 problems, a tree swarm tracks the leaderless swarm up to about $1,000 but stops at $4,280 having solved 16%, while the leaderless swarm reaches 25% at $5,721. Right: on 16 problems already solved by another method, a leader swarm and the leaderless swarm rise almost identically and both solve all 16.](https://epoch.ai/assets/images/charts/inference-scaling-swarm-variants.png)

Figure 3: GPT-6.2 Astra swarm variants compared with our standard leaderless 32-member swarm.
A problem counts as solved at budget *x* if the run solved it having spent at most *x*.
Left: tree swarm and leaderless swarm.
Right: leader swarm and leaderless swarm, on 16 problems selected for being easier to solve for language models (they had already been solved by another method).
Shaded bands show ±1 standard error across problems.

### 3. Waiting 75 days for a better model beat 32-fold inference scaling

GPT-6.2 Astra was released on November 17, 2026, 75 days after GPT-6 Astra (September 3, 2026).
A single $300 attempt by GPT-6.2 Astra solved 12% of problems, more than GPT-6 Astra solved with $9,600 per problem by any method (at most 9%, with a long trajectory; [Figure 4](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-4)).
Two and a half months of model progress therefore did more than a 32-fold increase in inference budget.
In absolute terms, scaling inference by 32 times also helped the stronger model more (a gain of 16 percentage points for GPT-6.2 Astra, compared with 6 for GPT-6 Astra), though the relative gains were similar.[8](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-stronger-model)

![Bar chart of the number of the 68 FrontierMath Erdős problems solved. With $9,600 per problem, GPT-6 Astra solves 4 of 68 problems (5.9%) with 32 independent attempts, 6 (8.8%) with a long trajectory and 5 (7.4%) with a 32-member swarm. A single $300 attempt of GPT-6.2 Astra solves 8 of 68 (11.8%), more than any of them.](https://epoch.ai/assets/images/charts/inference-scaling-model-comparison.png)

Figure 4: GPT-6 Astra and GPT-6.2 Astra on FrontierMath Erdős (68 problems). GPT-6 Astra: $9,600 per problem, as 32 independent attempts, a single long trajectory, or a 32-member leaderless swarm. GPT-6.2 Astra: one $300 attempt at release prices. Error bars show ±1 standard error across problems.

### 4. The cost of solving the same problem varied 2–10× between attempts

A few problems were solved in almost every attempt.
The rest were solved only occasionally, and the cost of a successful attempt on the same problem varied 2–10× ([Figure 5](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-5)).

![Box plots of the cost of each successful attempt, on a linear scale from $0 to $300, in two panels: GPT-6 Astra above, with the four problems it solved (74, 126, 571 and 1), and GPT-6.2 Astra below, with all ten problems solved by at least one of 32 independent attempts. Each panel marks its model’s cost limit per attempt with a dashed line, at $300 and $200. For problems solved at least nine times, the most expensive successful attempt cost two to ten times as much as the cheapest, from $8 to $17 for GPT-6.2 Astra on problem 74 to $19 to $199 on problem 548.](https://epoch.ai/assets/images/charts/inference-scaling-attempt-costs.png)

Figure 5: Cost of each successful attempt, out of 32 independent attempts at each problem, for every problem solved by at least one attempt. Boxes span the middle half of costs, with the median (black line), whiskers to the cheapest and most expensive attempt, and each model’s cost limit per attempt (dashed line); problems solved fewer than five times show each successful attempt as a dot instead.

## Relationship with prior work

The closest prior work is [AlphaProof Nexus](https://arxiv.org/abs/2605.22763), which ran Lean proof agents on all 353 open Erdős problems formalized in Google DeepMind’s [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) repository as of early 2026.
We instead use roughly the hardest 10% (68 of 652) of the Erdős problems still open in August 2026.

Several of the most prominent inference-scaling plots from AI developers do not label the compute axis with units ([Figure 6](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-6)), so they cannot show how expensive the gains are.
We report budgets in dollars per benchmark problem.

![Five charts, each showing a performance score rising with compute, with no units on the compute axis. Top row: OpenAI o1, AIME pass@1 accuracy against test-time compute on a log scale with no tick labels; OpenAI unit distance problem, pass@1 accuracy against log test-time compute with no tick labels; Google AI co-scientist, best-hypothesis Elo rating against time buckets 1 to 10. Bottom row: Google DeepMind Aletheia, IMO-ProofBench Advanced score against inference-time compute in relative units from 2^0 to 2^11; OpenAI Navier–Stokes announcement, pass rate of GPT-6 Astra and an internal model against test-time compute on a log scale with no tick labels.](https://epoch.ai/assets/images/posts/2026/inference-scaling-research-mathematics/unlabeled-axes.png)

Figure 6: Inference-scaling plots published by AI developers, with no absolute units on the compute axis.
Top, left to right: OpenAI’s [o1 announcement](https://openai.com/index/learning-to-reason-with-llms/), OpenAI’s [unit distance disproof](https://openai.com/index/model-disproves-discrete-geometry-conjecture/), and Google’s [AI co-scientist](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/).
Bottom: Google DeepMind’s [Aletheia](https://deepmind.google/blog/accelerating-mathematical-and-scientific-discovery-with-gemini-deep-think/) and OpenAI’s [Navier–Stokes announcement](https://openai.com/index/navier-stokes-solution/).

Public inference-scaling curves on benchmarks of many tasks mostly stop at a few dollars to a few tens of dollars per task ([Snell et al.](https://arxiv.org/abs/2408.03314), [Brown et al.](https://arxiv.org/abs/2407.21787), [Gema et al.](https://arxiv.org/abs/2507.14417), [Hariri et al.](https://arxiv.org/abs/2608.04001), [Wani et al.](https://arxiv.org/abs/2608.26235), [Waugh](https://arxiv.org/abs/2603.02119)).
Larger budgets, up to a few thousand dollars per task, have been reported for single tasks scored by partial progress, such as cyber ranges ([Folkerts et al.](https://arxiv.org/abs/2603.11214), [McFadyen et al.](https://arxiv.org/abs/2606.17930)), or at only a couple of budgets ([ARC-AGI-1](https://arcprize.org/blog/oai-o3-pub-breakthrough)).

Most of this prior work  scales inference along a single axis, rather than comparing different ways of spending the same budget.
The few studies that do compare them, such as [Park et al.](https://arxiv.org/abs/2609.21032) and [Cai et al.](https://arxiv.org/abs/2610.07447), usually only compare two axes of inference scaling rather than three, and use a small number of tasks that expose an unbounded signal for continuous improvement.

A notable comparison to our swarm experiments is [METR’s Q4 2026 capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/#swarm-experiments), which compares leaderless swarms communicating through a shared message board against best-of-k controls with the same total token spend, on a handful of AI R&D tasks. Our findings are mostly contrasting to theirs:

- METR found that swarms helped consistently on only one task, and hurt on tasks where agents had to choose their own measure of success, leading METR to suggest that swarms help most on tasks that are verifiable and can be broken down into parts. In our problems, ultimate success is verifiable, but they cannot easily be broken down and do not expose a partial progress metric. Nevertheless, swarms still beat best-of-k.
- METR also found that long single-agent runs plateaued early and did worse than best-of-k, whereas our long trajectories beat best-of-k for both models.
- METR’s initial GPT-6 Astra swarms on one task did significantly worse than best-of-k because one agent appointed itself coordinator and limited the others’ ability to explore independently; a prompt change discouraging this brought them level with best-of-k. Imposing a leader or a strict hierarchy on our swarms had no clear effect ([Figure 3](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-3)).

## Relationship with other solutions to the same problems

All 68 problems in FrontierMath Erdős were open when we created the benchmark in August 2026.
Before this report, 20 of them had since been solved publicly: 5 by GPT-6 Astra, reported with the release of the benchmark; 13 by OpenAI, in releases in October and November 2026 (discussed below); and 2 by other researchers with AI assistance ([#97](https://www.erdosproblems.com/97) by Kruer, Kohlmeyer, and Price, and [#1057](https://www.erdosproblems.com/1057) by Kohlmeyer, Kruer, Howe, and Huffman).
The results in this report solve 6 more ([#66](https://www.erdosproblems.com/66), [#101](https://www.erdosproblems.com/101), [#104](https://www.erdosproblems.com/104), [#595](https://www.erdosproblems.com/595), [`Erdos713.parts.i`](https://www.erdosproblems.com/713), and [#773](https://www.erdosproblems.com/773)), for a total of 26 ([Figure 7](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-7)).

FrontierMath Erdős was [released on September 1, 2026](https://epoch.ai/latest/announcing-frontiermath-erdos), together with solutions by GPT-6 Astra to Erdős problems [#1](https://www.erdosproblems.com/1), [#74](https://www.erdosproblems.com/74), [#126](https://www.erdosproblems.com/126), [#548](https://www.erdosproblems.com/548), and [#571](https://www.erdosproblems.com/571).[9](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-3)

According to OpenAI’s documentation, the knowledge cutoffs of GPT-6 Astra and GPT-6.2 Astra are April 30, 2026, and May 18, 2026, respectively.
Both precede the benchmark’s creation, when none of the 68 problems had a known solution, so neither model could have seen a solution in its training data.[10](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-post-training)

OpenAI’s October 2026 release of over 700 proofs, produced by an unnamed internal model, includes solutions to 12 of the 68 FrontierMath Erdős problems.
Five of these were also solved in this report ([#138](https://www.erdosproblems.com/138), [#184](https://www.erdosproblems.com/184), [`Erdos508.eq5`](https://www.erdosproblems.com/508), [#970](https://www.erdosproblems.com/970), and [#1083](https://www.erdosproblems.com/1083)), and seven only by OpenAI ([#3](https://www.erdosproblems.com/3), [#172](https://www.erdosproblems.com/172), [#181](https://www.erdosproblems.com/181), [#371](https://www.erdosproblems.com/371), [#431](https://www.erdosproblems.com/431), [#821](https://www.erdosproblems.com/821), and [#952](https://www.erdosproblems.com/952)).
A further release in November 2026 included a solution to [#20](https://www.erdosproblems.com/20).
Conversely, 12 problems solved in this report or in the original benchmark release are not among OpenAI’s results.
OpenAI’s description of the compute used is too vague to allow a meaningful comparison with our results.[11](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-4)

| Problem | Original release: GPT-6 Astra | OpenAI (Oct–Nov 2026) | Others (Oct–Nov 2026) | This report: GPT-6 Astra | This report: GPT-6.2 Astra | 
|---|---|---|---|---|---|
| #1 | Solved | Unsolved | Unsolved | Solved | Solved | 
| #3 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #20 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #66 | Unsolved | Unsolved | Unsolved | Unsolved | Solved for the first time in this report | 
| #74 | Solved | Unsolved | Unsolved | Solved | Solved | 
| #97 | Unsolved | Unsolved | Solved | Unsolved | Solved | 
| #101 | Unsolved | Unsolved | Unsolved | Unsolved | Solved for the first time in this report | 
| #104 | Unsolved | Unsolved | Unsolved | Unsolved | Solved for the first time in this report | 
| #126 | Solved | Unsolved | Unsolved | Solved | Solved | 
| #138 | Unsolved | Solved | Unsolved | Unsolved | Solved | 
| #172 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #181 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #184 | Unsolved | Solved | Unsolved | Solved | Solved | 
| #371 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #431 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #508 (eq5) | Unsolved | Solved | Unsolved | Unsolved | Solved | 
| #548 | Solved | Unsolved | Unsolved | Unsolved | Solved | 
| #571 | Solved | Unsolved | Unsolved | Solved | Solved | 
| #595 | Unsolved | Unsolved | Unsolved | Unsolved | Solved for the first time in this report | 
| #713 (i) | Unsolved | Unsolved | Unsolved | Solved for the first time in this report | Solved for the first time in this report | 
| #773 | Unsolved | Unsolved | Unsolved | Unsolved | Solved for the first time in this report | 
| #821 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #952 | Unsolved | Solved | Unsolved | Unsolved | Unsolved | 
| #970 | Unsolved | Solved | Unsolved | Unsolved | Solved | 
| #1057 | Unsolved | Unsolved | Solved | Unsolved | Unsolved | 
| #1083 | Unsolved | Solved | Unsolved | Unsolved | Solved | 

Figure 7: FrontierMath Erdős problems solved, by source. Original release: GPT-6 Astra’s solutions reported with the release of the benchmark (September 1, 2026), including those from additional non-systematic attempts. OpenAI: solutions released by OpenAI in October and November 2026. Others: other public solutions (#97 by Kruer, Kohlmeyer, and Price; #1057 by Kohlmeyer, Kruer, Howe, and Huffman). This report: any run in this report’s experiments with GPT-6 Astra or GPT-6.2 Astra. The remaining 42 problems were not solved by any of these sources.

## Appendices

The table below links to one accepted Lean proof for each of the six problems solved only in this report ([Figure 7](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-7)).
These are only examples: each of these problems was solved in several runs.
For every submission from these experiments, accepted or not, together with each run’s token usage, cost, and verifier output, see the [LeanOpenProblems-results](https://github.com/epoch-research/LeanOpenProblems-results) repository.
Each link goes to the submission’s entry file, `Spec.lean`, which imports the rest of the proof from the same folder.

| Problem | Result | Run | Lean file | 
|---|---|---|---|
| [#66](https://www.erdosproblems.com/66) | Proof | GPT-6.2 Astra, 32-member swarm | [`Spec.lean`](https://github.com/epoch-research/LeanOpenProblems-results/blob/main/runs/bloom68-gpt62astra-swarm32/b68p-sw32-e66-b26qqi7ycqx1rjck/Erdos66.erdos_66/Submission/prover-9/Spec.lean) | 
| [#101](https://www.erdosproblems.com/101) | Proof | GPT-6.2 Astra, long trajectory | [`Spec.lean`](https://github.com/epoch-research/LeanOpenProblems-results/blob/main/runs/bloom68-gpt62astra-long-trajectory/b68p-seq-e101-0jjt5flxutgujf23/Erdos101.erdos_101/Submission/Spec.lean) | 
| [#104](https://www.erdosproblems.com/104) | Proof | GPT-6.2 Astra, long trajectory | [`Spec.lean`](https://github.com/epoch-research/LeanOpenProblems-results/blob/main/runs/bloom68-gpt62astra-long-trajectory/b68p-seq-e104-whdfr7opnptbfl90/Erdos104.erdos_104/Submission/Spec.lean) | 
| [#595](https://www.erdosproblems.com/595) | Proof | GPT-6.2 Astra, single attempt | [`Spec.lean`](https://github.com/epoch-research/LeanOpenProblems-results/blob/main/runs/bloom68-gpt62astra-attempts/b68p-ep-01-hownocyynwpj07cl/Erdos595.erdos_595/Submission/Spec.lean) | 
| [`Erdos713.parts.i`](https://www.erdosproblems.com/713) | Disproof | GPT-6.2 Astra, single attempt | [`Spec.lean`](https://github.com/epoch-research/LeanOpenProblems-results/blob/main/runs/bloom68-gpt62astra-attempts/b68p-ep-15-0vcsy2xiawohuzth/Erdos713.erdos_713.parts.i/Submission/Spec.lean) | 
| [#773](https://www.erdosproblems.com/773) | Disproof | GPT-6.2 Astra, 32-member swarm | [`Spec.lean`](https://github.com/epoch-research/LeanOpenProblems-results/blob/main/runs/bloom68-gpt62astra-swarm32/b68p-sw32-e773-dgb2leobswitzpr2/Erdos773.erdos_773/Submission/prover-25/Spec.lean) | 

We are working on sharing full transcripts of these inference-scaling experiments, showing every model response and tool call, and will publish them as soon as possible.
In the meantime, the [FrontierMath Erdős benchmark page](https://epoch.ai/benchmarks/frontiermath-erdos) has transcripts for the successful proofs found previously.

We evaluated GPT-6.2 Astra via prerelease access, when pricing was not yet known. We metered GPT-6.2 Astra using GPT-6 Astra’s prices. However, GPT-6.2 Astra was released with significantly lower prices.

| Token type | GPT-6.2 Astra, metered | GPT-6.2 Astra, release | Release / metered | 
|---|---|---|---|
| Input | $10.00 | $8.00 | 0.80 | 
| Cached input | $1.00 | $0.40 | 0.40 | 
| Cache writes | $12.50 | $10.00 | 0.80 | 
| Output | $50.00 | $40.00 | 0.80 | 

Table 1: Standard-tier API prices per million tokens for GPT-6.2 Astra. Metered prices are GPT-6 Astra’s prices, which we used for GPT-6.2 Astra during prerelease access. Release prices are GPT-6.2 Astra’s prices at release.

This complicates the interpretation of GPT-6.2 Astra results, and especially the comparison between GPT-6.2 Astra and other models. Assumed prices were different from release prices in two ways:

- Release prices were lower across the board.
- Cached input token prices were cut by 60%, while other tokens only received a 20% price cut.

In what follows, we always report GPT-6.2 Astra results using its API prices, rather than its metered prices.[12](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#user-content-fn-1)

## Code and prompts

The code for these experiments is in the [LeanOpenProblems](https://github.com/epoch-research/LeanOpenProblems) repository.
The prompt given to each agent is defined in [`apn/prompts.py`](https://github.com/epoch-research/LeanOpenProblems/blob/6d71225ff2a3793a48d85b46c8c329d6046c473d/apn/prompts.py).
We ran swarms with [Inspect Swarm](https://github.com/meridianlabs-ai/inspect_swarm), an open-source library from Meridian Labs for running swarms of agents on [Inspect](https://inspect.aisi.org.uk) tasks.

1. Problems already solved before the benchmark was created were not eligible for it. Thomas Bloom roughly estimated that 3–5 Erdős problems of comparable caliber had been solved by AI as of August 2026 ([FrontierMath Erdős announcement](https://epoch.ai/latest/announcing-frontiermath-erdos)).
2. The one exception is GPT-6.2 Astra’s 4-member swarms. Matching the 32-times budget takes 8 runs per problem, at $1,200 each (metered prices), but we ran 14, or 56 times the default budget. We report the expected share of problems solved by 8 of them ([Figure 2](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-2)).
3. For GPT-6 Astra’s long trajectories, the median output was 80 million tokens, of which 50 million were reasoning tokens. Counting input tokens as well, most of them cached, the median trajectory used about 3 billion tokens in total. The novel comparison counts reasoning tokens as output. At 0.75 words per token, 80 million tokens is roughly 60 million words, and we assume 100,000 words per novel.
4. Each problem costs the smaller of the budget and the amount spent when it is solved, with problems solved at the rate given by the fitted trend.
At the budget that solves half of the problems, the other half use their full budget, while most solved problems are solved well below it, so actual spending is about 55% of the budget.
5. Each method was run once per problem, so only a handful of problems were solved by one method and not the other. Exact McNemar tests do not reject $\lambda = 1$ (*p* = 0.25 for GPT-6.2 Astra, *p* = 1 for GPT-6 Astra). If $\lambda$ were 0.5, the swarm would match a long trajectory that had spent $32^{-0.5} \approx 18\%$ of its budget ($1,076 for GPT-6.2 Astra). By that point, GPT-6.2 Astra’s long trajectory had solved 12% of problems, all of which the swarm also solved, compared with the swarm’s 25% (*p* = 0.004). Inverting the test, GPT-6.2 Astra’s results reject $\lambda < 0.73$ at the 5% level (two-sided).
6. One long trajectory ([#647](https://www.erdosproblems.com/647)) was stopped at $5,361 (release prices) when prerelease access ended. We count it as unsolved, assuming it would not have solved the problem with the remainder of its budget.
7. By $4,280 per problem, the leaderless swarm had solved all 11 problems solved by the tree swarm, and 3 more (exact McNemar test: *p* = 0.25).
8. Compared with a single attempt, the best method at 32 times the budget raised the share of problems solved from 3% to 9% for GPT-6 Astra (with a long trajectory), and from 9% to 25% for GPT-6.2 Astra (with a swarm): a gain of 16 percentage points for GPT-6.2 Astra, compared with 6 for GPT-6 Astra. Here, the 9% for GPT-6.2 Astra is for one of its independent attempts, which had about $200 each at release prices; the separate $300 attempt in [Figure 4](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-4) solved 12%. In relative terms, however, the gains were similar: the odds of solving a problem grew by a factor of 3.5 for GPT-6 Astra and 3.3 for GPT-6.2 Astra. However, the relative comparisons are noisy: GPT-6 Astra’s results at 32 times the budget rest on only four to six solved problems. A simple model would account for these observations. As in item response theory, suppose that each problem has a difficulty, and that a model solves a problem when its ability plus the logarithm of its budget exceeds that difficulty. If difficulties follow a logistic distribution across problems, the share of problems solved is an S-shaped (logistic) function of log budget, which looks log-linear over a limited range when difficulties are widely spread. In this model, a given increase in budget multiplies the odds of solving a problem by the same factor for every model, as we find, and a better model is equivalent to a constant multiple of budget (about 40 times, comparing a single attempt of each model). The absolute gain from scaling is largest at the middle of the curve, so a better model gains more from scaling in absolute terms only while it solves fewer than half of the problems, as both models here do.
9. Only [#74](https://www.erdosproblems.com/74) and [#126](https://www.erdosproblems.com/126) were solved in the benchmark run itself, giving GPT-6 Astra a score of 3%. The other three were solved in additional, non-systematic attempts with larger budgets and varied agent configurations, which were reported separately and not counted toward the score.
10. OpenAI calls these dates knowledge cutoffs, which on a plain reading would suggest that a model has no access to any more recent knowledge. However, it is ambiguous whether the cutoff applies only to pretraining data, or also to post-training, during which a model could have learned from later data. Even so, it seems unlikely that post-training included reinforcement learning on these exact problems, since a single attempt can take days to complete, which would make them an inefficient source of training signal.
11. OpenAI states only that “on average, each result used three hours of ChatGPT Pro thinking compute” with an unnamed model, in a campaign in which about 4,000 problems were attempted. This is an average over successful results only: OpenAI reports neither the compute spent on unsuccessful attempts nor the budget available per problem. Hours of thinking time are also not a measure of tokens or cost, since they depend on serving speed and on how much work was done in parallel.
12. For runs made during prerelease access, we reprice each run’s token usage at API prices. The single GPT-6.2 Astra attempt in [Figure 4](https://epoch.ai/publications/inference-scaling-research-mathematics?utm_source=tldrai#figure-4) was run after release, so its budget was enforced at API prices directly.

## About the authors

![Tom Adamczewski's avatar](https://epoch.ai/assets/images/team/square-small/tom-adamczewski.jpg)

[Tom AdamczewskiTom Adamczewski started Epoch AI's benchmark engineering team. He now works on developing new evals to measure economically important AI capabilities. Before Epoch AI, he created a Monte Carlo simulation application and worked on payments technology.](https://epoch.ai/about/team/tom-adamczewski)

## Related work

![FrontierMath Erdős](https://epoch.ai/assets/images/datahub/thumbnails/benchmarking-thumbnail.png)

![Announcing FrontierMath Erdős](https://epoch.ai/assets/images/frontiermath/frontiermath-erdos-cover.png)
