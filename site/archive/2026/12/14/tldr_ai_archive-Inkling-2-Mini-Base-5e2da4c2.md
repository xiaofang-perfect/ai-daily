---
title: "Inkling 2 Mini Base"
source: TLDR AI · 2026-12-14
url: https://thinkingmachines.ai/news/inkling-2-mini-base/?utm_source=tldrai
date: 2026-12-14
published_at: 2026-12-14T12:00:00+00:00
tag: 工具开源
item_id: 5e2da4c29c82de75
---
Today we are releasing Inkling 2 Mini Base to facilitate open research into model character and alignment. This model is the base checkpoint from which [Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/) was post-trained.

Most AI models people interact with, including Inkling 2 Mini, are LLM assistants. They are post-trained to take turns in dialogue, follow instructions, and complete tasks. Base models don’t respond to the user like assistants; they simply produce a continuation of the text they are prompted with, one token at a time. This lets researchers study what models are like without assistant training.

Our aim with Inkling 2 Mini Base is to provide a small but capable base model that allows cost-effective experimentation and post-training. Base models are particularly useful for studying how character training shapes the personas models adopt, how they choose to act, and how they relate to the world. There are many open questions about how model behavior and generalization are shaped by post-training; we hope this release can support the community studying these areas.[Simulators](https://www.lesswrong.com/posts/vJFdjigzmcXMhNTsx/simulators), janus, 2022, [The Persona Selection Model: Why AI Assistants might Behave like Humans](https://alignment.anthropic.com/2026/psm/), Marks, Lindsey, and Olah, 2026

Inkling 2 Mini Base is released with open weights and is available on [Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) and [Tinker](https://thinkingmachines.ai/tinker/).

## What is a base model?

Phases of training

1. 1\. PretrainingNext-token prediction on raw web and multimodal data
2. 2\. SFT / midtrainingNext-token prediction on chat and agentic traces
3. 3\. Reinforcement learningReward-based training on the model’s own rollouts
4. Inkling 2 Mini Base
5. Inkling 2 Mini

Modern LLM training happens in several steps, each imparting different abilities to the model. We categorize the phases of training into three main stages:

- **Pretraining:** The model takes trillions of tokens of text, code, and images, one at a time, and learns to predict the next token. Attending over long context and looping can also be trained in this stage. The product of pretraining is a base model.
- **Supervised fine-tuning (SFT) / midtraining:** The model does next-token prediction on data curated for subject matter and for specific formats we want the model to respond with like conversations, reasoning traces, and agentic rollouts. This teaches the model to follow instructions, think step by step, and use tools. The result is an assistant which responds to prompts and can reason better over the trained subjects.
- **Reinforcement learning (RL):** After midtraining, the model trains with RL. Updating on long rollouts trains the model in goal-directed reasoning and behavioral alignment.

A base model behaves more like autocomplete than a chatbot. When prompted with “What is the capital of France?” it will likely not answer “Paris.” It might carry on with a list of questions, a multiple-choice worksheet, or an online Q&A page—whatever it thinks is supposed to come next. It also doesn’t separate its response from a chain-of-thought scratchpad, a behavior that is learned in post-training.

Inkling 2 Mini chat model

Inkling 2 Mini Base base model

## Why release a base model?

When you fine-tune from a post-trained checkpoint, you’re inheriting the persona and response format the developer trained into the model. This is useful for building a ready-to-use assistant, but it can get in the way of building something different or studying how post-training works.

We are releasing Inkling 2 Mini Base to enable the scientific community to study base model behavior and post-training techniques from a clean starting point.

A few research directions we are especially excited to see researchers use Inkling 2 Mini Base for include:

- **Custom characters and non-assistant personas.** Starting from the base model lets you shape a model’s character directly. This is especially useful when you are training a model to take on a character of your own design, or building non-assistant personas and simulated worlds.[Open Character Training: Shaping the Persona of AI Assistants through Constitutional AI](https://arxiv.org/abs/2511.01689), Maiya et al., 2025, [Zero](https://movingcastles.world/posts/zero), Moving Castles, 2026
- **Midtraining and post-training science.** Because they haven’t been post-trained, base models are a good starting point to experiment with midtraining interventions, SFT recipes, RL algorithms, and alignment techniques to examine how they change model behavior.[Model Spec Midtraining: Improving How Alignment Training Generalizes](https://arxiv.org/abs/2605.02087), Li et al., 2026
- **Base-model exploration.** Some researchers use base models directly for branching generation (“looming”), sampling diverse continuations, or probing raw model priors.[Loom: interface to the multiverse](https://generative.ink/posts/loom-interface-to-the-multiverse/), janus, 2021 To do this, they need base models whose output distribution hasn’t been narrowed by RL.

## About Inkling 2 Mini Base

Inkling 2 Mini Base shares the same 26.4B-parameter looped Mixture-of-Experts architecture as Inkling 2 Mini. It uses 3.4B active parameters per token, with 5.4B total active across the three passes.

As detailed in the [Inkling 2 Mini announcement](https://thinkingmachines.ai/news/inkling-2-mini/), after an initial phase of pretraining we pruned two-thirds of the model’s experts. The lost capacity was recovered with a healing phase in which the model was distilled from a larger internal base model.

Inkling 2 Mini Base is the checkpoint at the end of healing. Because of the extra step of pruning and distillation, the model’s token probability distribution partly reflects that of the larger teacher, not just that of the pretraining data. But since it hasn’t been post-trained, its behavior is still diverse. It adapts to different prompts and gives varied responses to repeated samples from the same prompt, instead of collapsing towards a fixed attractor state.

For full architecture details, safety considerations, and limitations, see the [model card](https://thinkingmachines.ai/model-card/inkling-2-mini-base/).

## Experiment with Inkling 2 Mini Base today

Inkling 2 Mini Base is meant for fine-tuning and research experiments rather than out-of-the-box chat.

- **Hugging Face:** Download the weights under an Apache 2.0 license on [Hugging Face](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base).
- **Tinker:** Sample completions or run LoRA fine-tuning on [Tinker](https://thinkingmachines.ai/tinker/)—see the [Tinker docs](https://tinker-docs.thinkingmachines.ai/) and [Tinker Cookbook](https://github.com/thinking-machines-lab/tinker-cookbook) for getting-started examples and base-model fine-tuning recipes.

If you are interested in working with larger base models (e.g., Inkling 2 Small Base), please reach out to [\[email protected\]](https://thinkingmachines.ai/cdn-cgi/l/email-protection#660f080d0a0f080126120e0f080d0f08010b07050e0f08031548070f).
