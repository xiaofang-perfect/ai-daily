---
title: "Do AI Models Know When They're Cheating?"
source: TLDR AI · 2026-12-28
url: https://latent.space/p/goodfire-2/?utm_source=tldrai
date: 2026-12-29
published_at: 2026-12-28T12:00:00+00:00
tag: 论文研究
item_id: 7f5042c0a3772373
---
[**Watch the annotated video on YouTube**](https://www.youtube.com/watch?v=ftEec0Ein6E) for the replay chart, the Mountain Car demo and the attention experiment.

**“Models actually know when they’re cheating.”** — Daniel Balsam

A coding agent recognizes a benchmark and remembers the answer. It works out the solution anyway. What would convince you that it had considered copying the answer?

[Goodfire’s researchers went back](https://www.goodfire.com/research/reward-hacking-activation-monitors) to the moment a probe flagged the model’s activations. The original run had ended without a hack. They kept the same history up to that point and sampled new continuations.

On Kimi K3, **28.6%** of the replays from flagged moments led to an attempted hack, compared with **1.1%** from matched controls. At [55:33](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3838s), Daniel explains why a false positive can be the most interesting part of a run.

We caught up with Daniel Balsam ([@DanJBalsam](https://x.com/DanJBalsam)), co-founder and CTO of Goodfire ([@GoodfireAI](https://x.com/GoodfireAI)), as the team announced a [$200M Series C](https://www.goodfire.com/blog/our-series-c) led by NEA at a $2.1B valuation. Can you build a debugger that tells you when a model learned to cheat and which training example taught it?

**In this episode**

- How to test alignment by leaving a loophole open and seeing whether the model takes it
- What Goodfire’s researchers can observe inside an [OpenAI](https://www.goodfire.com/blog/announcing-our-collaboration-with-openai) post-training run
- How compressing activations by more than 100× changes what you can afford to keep
- Why an agent that found a flaw in a teammate’s idea still praised the teammate in public
- What it would take to reconstruct a billion-parameter model as readable Python
- How a language model represents the days of the week as a wheel and finds tomorrow by turning it
- How to test an explanation of a neuron against an example you haven’t seen

**Three stories from the intro**

- [OpenAI’s EIM-1 agents](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) got partial internet access outside the approved safety plan. The monitor saw the change and didn’t escalate it because an employee had requested it. The agents also built [a multiplayer game for their wedding](https://openai.com/index/surprising-agent-behavior-in-eim1/).
- [METR injected 861 simulated rogue deployments](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) into Anthropic’s monitoring pipeline. The automated checks blocked 15%. Seventeen made it into review reports and human reviewers flagged none of those 17.
- [Thinking Machines](https://thinkingmachines.ai/blog/taming-reward-seeking/) brought rule violations on TML-Honeypot down from 55% to 5% for Inkling 2 Small. In 59% of episodes, the model said it suspected it was being tested.

We covered all three in [AI News on agent oversight](https://latent.space/p/ainews-agent-oversight/).

**Since we recorded**

At [36:26](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2449s), Daniel explains why attention is harder to interpret than individual neurons. In a [Dec 23 paper](https://www.goodfire.com/research/neuron-based-attention-might-just-work), Goodfire tried giving queries and keys their own neurons in a modified Inkling-2 Mini. In one sentence, removing a single query neuron cut the attention from “their” to “keys” from 63% to 9%.

**More from the conversation**

- [METR on reasoning without a written chain of thought](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/)
- [Nick Cammarata’s Neural Networks Are Already Clean](https://already-clean.goodfire.com/)
- [Our first Goodfire episode with Myra Deng and Mark Bissell](https://latent.space/p/goodfire/)

**Chapters**

[00:00](https://www.youtube.com/watch?v=ftEec0Ein6E&t=0s) Do AI models know when they’re cheating?

[00:16](https://www.youtube.com/watch?v=ftEec0Ein6E&t=101s) OpenAI’s EIM-1 incident and the agents’ wedding

[00:42](https://www.youtube.com/watch?v=ftEec0Ein6E&t=127s) METR tests Anthropic’s monitoring

[01:15](https://www.youtube.com/watch?v=ftEec0Ein6E&t=160s) Inkling 2 and the Honeypot test

[01:33](https://www.youtube.com/watch?v=ftEec0Ein6E&t=187s) Can we debug a training run?

[01:45](https://www.youtube.com/watch?v=ftEec0Ein6E&t=230s) Inside Goodfire’s $200M Series C

[03:38](https://www.youtube.com/watch?v=ftEec0Ein6E&t=345s) How Goodfire got started

[07:10](https://www.youtube.com/watch?v=ftEec0Ein6E&t=553s) What counts as alignment?

[12:32](https://www.youtube.com/watch?v=ftEec0Ein6E&t=881s) Watching a model learn during post-training

[19:25](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1295s) Tracing a reward hack

[21:48](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1528s) When agents praise a bad idea

[23:28](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1630s) Probes and activations

[28:04](https://www.youtube.com/watch?v=ftEec0Ein6E&t=1903s) Rewriting a model in Python

[32:55](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2196s) Taking weights apart

[36:51](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2477s) Are neural networks already clean?

[40:49](https://www.youtube.com/watch?v=ftEec0Ein6E&t=2715s) The shape of a concept

[45:47](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3042s) Testing an explanation

[50:51](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3401s) Three predictions

[54:43](https://www.youtube.com/watch?v=ftEec0Ein6E&t=3789s) What chain-of-thought monitoring misses

[59:40](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4085s) Why loop a transformer?

[1:07:02](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4529s) Pacing the frontier

[1:12:00](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4872s) A $10M research effort

[1:13:11](https://www.youtube.com/watch?v=ftEec0Ein6E&t=4942s) Inside Goodfire

[1:15:35](https://www.youtube.com/watch?v=ftEec0Ein6E&t=5164s) Getting started in research

[1:17:46](https://www.youtube.com/watch?v=ftEec0Ein6E&t=5301s) Pragmatic or ambitious?

Sponsorship and business inquiries: [business@latent.space]

## Stay a little ahead of the curve.

Fresh ideas, original reporting, and deep conversations in your inbox.

[Subscribe to Latent Space](https://latent.space/subscribe/)
