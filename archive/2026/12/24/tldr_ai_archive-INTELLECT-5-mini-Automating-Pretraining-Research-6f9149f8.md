---
title: "INTELLECT-5-mini: Automating Pretraining Research"
source: TLDR AI · 2026-12-23
url: https://www.primeintellect.ai/pretraining?utm_source=tldrai
date: 2026-12-24
published_at: 2026-12-23T12:00:00+00:00
tag: 论文研究
item_id: 6f9149f8e9732df8
---
# INTELLECT-5-mini: Automating Pretraining Research

Less than two months after forming our pretraining team, we’ve finished training INTELLECT-5-mini, a 3.6B active, 87B total parameter model trained from scratch in five and a half days.

[Elie Bakouch](https://x.com/eliebakouch)

[Sebastian Müller](https://x.com/omouamoua)

[Garrett Goon](https://x.com/GoonGarrett)

[Prime Intellect Team](https://x.com/primeintellect)

# INTELLECT-5-mini: Automating Pretraining Research

Today, we share the first results from INTELLECT-5, a family of open models we’re training from scratch at Prime Intellect.

We’ve spent the past two years building infrastructure for post-training frontier models. With INTELLECT-4, we trained a best-in-class flash model built on a DeepSeek base model. With INTELLECT-5, we move to own the full stack, and are pretraining it from scratch.

This gives us the freedom to decide how we build models and to design every stage of training with the next one in mind. With INTELLECT-5, we’re laying the foundations for a long-term effort to advance the science of pretraining at scale. Pursuing this ambition at the pace and depth we wanted has led us to rethink how research itself is conducted, building the infrastructure and developing new ways for human researchers and AI agents to work together.

Less than two months after forming our pretraining team, we’ve finished training **INTELLECT-5-mini**, an 87B-parameter model with 3.6B active parameters per token. We trained it on 5.5 trillion tokens in five and a half days on 1,024 H100s. Our first results already place INTELLECT-5-mini on the Pareto frontier of loss versus pretraining compute among other open base models.

We want the research behind INTELLECT-5 to be as valuable to the community as the models themselves. We’ve learned a great deal from the work shared by teams at [NVIDIA](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-Base-BF16), [Marin](https://marin.community/), DeepSeek, Moonshot and many others, and we’re excited to contribute our own discoveries to the growing body of open research on pretraining.

## Training INTELLECT-5-mini

There are three of us on the pretraining team. One of the most remarkable things about working with agents has been the sheer number of ideas we can afford to investigate thoroughly.

Much of our research happens in close collaboration with agents. We develop hypotheses and design experiments around a multidimensional scaling ladder, which we continuously refine as results come in. Agents have considerable autonomy throughout this process, implementing ideas, tuning baselines, running experiments and investigating unexpected behavior. This allows us to pursue many research directions in parallel while maintaining a high standard of scientific rigor. In a matter of weeks, we were able to improve nearly every component of our pretraining pipeline multiple times.

This collaboration extends well beyond the design of the model. Agents wrote and optimized most of the custom GPU kernels we used to train INTELLECT-5-mini and played a central role in operating the cluster itself.

For the full five and a half days of training, an operator agent continuously monitored the health of our 1,024 H100s, investigated anomalies in training metrics and coordinated evaluations and failure recovery. **We achieved 91.6% goodput over the entire run without a single human intervention on the infrastructure side.**

## At the Pareto frontier of pretraining efficiency

One of the most informative ways to assess the quality of a pretraining recipe is to measure how efficiently a model learns to predict unseen text as the amount of compute spent on training is increased.

To understand how INTELLECT-5-mini compares with other open models, we evaluated 82 checkpoints throughout training on [UncheatableEval](https://huggingface.co/datasets/Jellyfish042/UncheatableEval-2026-10), a collection of recently published documents spanning 15 domains, and plotted its loss alongside 27 other base models.

Despite the recency of the dataset, our own data collection efforts resulted in some overlap with INTELLECT-5-mini’s training corpus. We took a deliberately conservative approach to contamination, removing every document we suspected INTELLECT-5-mini might have seen during training and evaluating every model on the same filtered set. We discuss this in more detail below.

**INTELLECT-5-mini reaches the Pareto frontier of loss versus pretraining compute among the models we evaluated.** At 5.5 trillion training tokens, it achieves a loss of 0.5540 bits per byte overall and 0.3485 on code. Of the ten models with lower overall loss, nine used more than 12 times as much pretraining compute by our estimates. Our estimate for Hy4 Flash is 9.9×, assuming the same number of training tokens per active parameter as INTELLECT-5-mini.

We estimate pretraining FLOPs as `6 × active_parameters × training_tokens`.

Some models publish token counts for only parts of pretraining. For them, we use a lower bound estimate of the pretraining tokens gathered from publicly available information to compute the pretraining FLOPs:

- We use 30T tokens for Ling 3.0 Flash and Laguna M.1 (reported as more than 30T for Laguna)
- 21T for Nemotron 3.5 Super VL (20T foundation tokens plus 1T distillation)
- 19T for MiniCPM5 (15T stable plus 4T decay, before the long-context stage)
- 15T for Qwen3-Coder-Next (Qwen3-Next pretraining, before additional code training)
- For [Nemotron 3.5 Lightning](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Super-and-Lightning-Technical-Report.pdf), we include the cost of pretraining [Nemotron 3 Nano](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3-Nano-Technical-Report.pdf) (25T tokens at 3.5B active parameters). We add [1T tokens of distillation and 21B tokens of long-context training](https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Super-and-Lightning/) at 3B active parameters. We omit the warmup with the backbone frozen.

For both Gemma 4 models, Qwen3.5, [Hy4 Flash](https://huggingface.co/tencent/Hy4-flash-base) and [Inkling 2 Mini](https://thinkingmachines.ai/model-card/inkling-2-mini-base/), no token counts are known. Therefore, we conservatively assume the same ratio of training tokens to active parameters as INTELLECT-5-mini, about 1,528. This ratio is likely an underestimate for smaller models, since of the seven other models with fewer than 6B active parameters and published token counts, six used more than twice that ratio.

For Hy4 Flash, we use the 11.3B active parameters in its text model.

We're less confident in our FLOPs estimate for Inkling 2 Mini given several factors, including its looped Transformer architecture, pruning and distillation from a larger model, and the lower tokens-per-parameter ratio used during the first phase of Inkling 2 Small's pretraining.

**Accounting for differences in training duration**

Models are trained at different ratios of training tokens per active parameter (TPP). By default, we use each model’s full estimated pretraining budget, following the convention used in other pretraining releases.

This introduces two potential biases. For models without published token counts, we assume INTELLECT-5-mini’s TPP of approximately 1,528. We suspect this underestimates both their training compute and our effective compute multipliers, particularly for smaller models.

Conversely, for models trained at higher TPP, the diminishing returns of additional training tokens can lead us to overestimate the efficiency gains attributable to our recipe alone.

To illustrate how sensitive our results are to these differences, both charts include an optional **Match INTELLECT-5-mini’s TPP** toggle. When enabled, we recompute each model’s training budget and the corresponding compute multipliers using our TPP, keeping its active parameter count and measured loss unchanged.

For example, a model trained at twice our TPP would see its estimated FLOPs and compute multipliers halved. This is a sensitivity analysis. We make no prediction about the loss that model would have achieved with half its training tokens.

How much compute would we need to match each model’s loss? We fit a curve to the final, unaveraged checkpoints of smaller runs and anchored it to INTELLECT-5-mini’s final unaveraged checkpoint at 5.5 trillion tokens. We divide each model’s estimated pretraining compute by the compute our curve predicts we’d need to reach the same loss.

On code, our predicted multiplier over Marin Mochi is **32.9×**. In INTELLECT-5-mini’s run, the exponential moving average (EMA) of its weights first matched Marin Mochi’s loss at 3.02 trillion tokens. By then, INTELLECT-5-mini had used 2.6% of Marin Mochi’s estimated training compute, giving an observed multiplier of **38.5×**.

**Predicted** uses scaling laws derived from a multidimensional scaling ladder spanning different model sizes and training budgets. We made several improvements to our training recipe after generating our initial predictions, so we consider these estimates a rough lower bound on our compute efficiency gains. We'll discuss this in more detail in our upcoming technical report.

**EMA match** uses the compute spent by the first checkpoint at which INTELLECT-5-mini's averaged weights matched or beat the target loss. Since we evaluate at discrete intervals, this gives a lower bound on the observed compute multiplier.

We reached 57 of the 81 targets, 42 of them with less compute than predicted. For the remaining 24, we report only the prediction.

These comparisons depend on the evaluation. A model’s training mixture and even the formatting of its documents can give it an advantage on a particular set of texts. The models also differ in how many tokens they trained on per active parameter. We’re studying how these results change with scale, context length and post-training.

## Performance on our internal code benchmark

We've chosen to report results on both public and private evaluations. UncheatableEval is increasingly used to evaluate open base models, making it a natural reference point for other teams to compare their own results against ours.

Measuring pretraining loss on an internal codebase is also a well-established practice, as documented by [OpenAI](https://cdn.openai.com/papers/gpt-4.pdf) and [Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier). A large private codebase with a sufficiently long history provides a particularly valuable signal for tracking progress across generations of models, while minimizing both the risk of training data contamination and the prevalence of LLM-generated code.

We’re a relatively young company and open-source much of the software we develop. This makes it challenging to construct a sufficiently large and diverse evaluation from our own private codebase alone.

We’ve therefore been developing our internal code benchmark using data collected independently of our pretraining corpus. The benchmark gives equal weight to predicting complete files from private repositories and predicting very recent changes to public repositories given the surrounding code. For the latter, we have been very careful about memorization for our own model, preferring to disadvantage INTELLECT-5-mini in the measurements to allowing known contamination.

We selected public repositories across a diverse range of domains, including ML infrastructure and frameworks, modern software development, scientific computing, engineering and more.

We’d love to work with other open and closed research labs to build a shared, semi-private benchmark drawing on a diverse collection of private codebases. We think it’s important to have a common reference point for tracking progress in pretraining across labs.

We scored the same bytes in every file and edit for all 28 models. Motif 3’s tokenizer sometimes combined the opening prompt with the first bytes we wanted to score, or dropped a space before a newline. In those cases we encoded the affected spans separately to preserve the original text and the scoring boundary.

## Checking for memorization

To avoid overstating our results, we took a deliberately conservative approach to what qualifies as unseen data, and filtered UncheatableEval accordingly. A document can be newly published while containing substantial passages that have been available online for years.

We searched our pretraining corpus for exact and partial matches to documents in UncheatableEval and removed all documents with significant overlap. We also measured the loss of every eval document on each of our 82 checkpoints and removed any whose loss fell by 5% or more between consecutive checkpoints, relative to the typical change in its category, even when we couldn’t find a matching training document.

That leaves 5,525 of the original 7,500 documents, including 894 of the 2,000 code files. We applied these exclusions once and scored all 28 models on exactly the same documents. Because the loss filter removes text INTELLECT-5-mini found easy, it raises INTELLECT-5-mini’s loss on what’s left.

To determine the effect of contamination, we traced each match back to the training step at which it was encountered, and measured how the loss on the corresponding evaluation document changed across neighboring checkpoints.

Take the Wikipedia page [Bibliography of Edith Stein](https://en.wikipedia.org/wiki/Bibliography_of_Edith_Stein), for example. Approximately 75% of its eight-token sequences also appear in an [older article about Edith Stein](https://en.wikipedia.org/wiki/Edith_Stein), which INTELLECT-5-mini encountered twice during pretraining.

**Loss on the bibliography dropped by 15.3% after the first exposure and 11.3% after the second**, gradually returning toward its previous trajectory in both cases.

We also tracked what happens when INTELLECT-5-mini trains on something related to an evaluation document in a wider sense, such as another version of a file, a paper by the same authors, or earlier coverage of the same story, and measured how it affects the loss on the evaluation document. To determine what the change in loss from seeing the document means, we compared it against the median loss of the same category, over the same steps.

We searched the training data for multiple types of relationship with each evaluation document: different versions of the same file, the same author on different texts, or news coverage of the same event. To caveat, we only searched a subset of the training data for large sources, and even in smaller sources, we cannot rule out having missed some matches. Still, the search was thorough.

For each relationship we show the loss impact from the first reading we observed. A document can appear in more than one row, though we try to separate them: we skip relationships that follow a known text match, and we skip weak matches when a stronger text match falls in the same interval. To ensure meaningful data, rows with fewer than five distinct training items are left out.

The numbers we show are ratios: we calculate the loss on the evaluation document in question at two checkpoints, right before and right after the model saw the related training documents. We divide this ratio by the median ratio for its category over the same interval, taking the medians in log space. Each dot below the table represents one checkpoint interval. There are fewer observations near the start and end of training.

We show the medians of these ratios with their 95% bootstrap intervals. To compute the intervals, we resampled training items with replacement. If one training item matches multiple evaluation documents, those evaluation documents are always included or excluded together as a group. As controls, we took the 20 documents closest in byte length from the same category with no known relationship, and measured their losses at the same steps before any loss-based filtering.

In the figure below, the bootstrap intervals are represented by the colored bars in the top and the shaded bands in the bottom part of the figure. Gray boxes in the top part show the central 95% of medians when one control is drawn per document. The gray band below shows the middle 80% of individual controls.

We consistently see a more literal appearance of the same text leading to a stronger reduction in loss. We also see that the reduction in loss relative to the rest of the category weakens over time. This effect is weak for GitHub repositories, even inverting when the model sees another file from the same repository. It is very strong for papers and general text.

## Interpreting perplexity evaluations

Perplexity is one of several metrics we use to guide our pretraining decisions, so we care about how reliably it captures improvements in our models. In their Beam 2.0 pretraining blog, for example, Reflection showed that even subtle changes in how we present the same code to a model can affect relative model rankings.

For our internal code benchmark, we studied the impact of repository selection, formatting, weighting, in-context learning, context length, memorization, date and more.

In a separate study, we compared commits from early 2025 and late 2026 across the same 17 repositories. All models in that study had higher loss on the newer code, but the increase was smaller for INTELLECT-5-mini and Inkling 2 Mini than for their peers on average.

Several factors could explain this pattern. Older commits are more likely to overlap with pretraining data (we filter for our model but can’t filter for others), while models trained on more recent data may benefit from greater familiarity with modern libraries and APIs. We also tried filtering out commits using a few explicit markers of AI assistance. This had little effect on the trend, though the extent to which these markers capture AI-generated code remains unclear.

Interestingly, the newer code was also less repetitive and harder to compress, suggesting that part of what we're measuring may be how well different models generalize to more challenging code.

We see evaluation science as a core part of our pretraining research and expect our internal benchmarks to evolve as we continue this work. We'll share a more detailed account of these experiments in our upcoming technical report.

We limited our comparisons to base models, as post-training tends to increase perplexity on these evaluations. When a base checkpoint isn't publicly available, one way to approximate its loss is to fine-tune the post-trained model on pretraining-formatted data, as demonstrated by Thinking Machines and Reflection. For now, we've prioritized other uses of our compute, but we plan to explore base recovery in future evaluations.

## What’s next

We’re now pretraining INTELLECT-5, a substantially larger model building on the research behind INTELLECT-5-mini.

We’ll be sharing a detailed technical report covering our architecture, training recipe, ablations and what we’ve learned from conducting pretraining research in close collaboration with agents.

With INTELLECT-4, we showed how far we could push reinforcement learning on an existing open base model. With INTELLECT-5, we get to find out how much further we can go when we design the entire model for it from the ground up.

## Citation

```
@article{intellect5mini,
  author = {Bakouch, Elie and Müller, Sebastian and Goon, Garrett},
  shortauthor = {{Prime Intellect}},
  title = {{INTELLECT-5-mini: Automating Pretraining Research}},
  journal = {Prime Intellect Blog},
  year = {2026},
  url = {https://www.primeintellect.ai/pretraining}
}
```
