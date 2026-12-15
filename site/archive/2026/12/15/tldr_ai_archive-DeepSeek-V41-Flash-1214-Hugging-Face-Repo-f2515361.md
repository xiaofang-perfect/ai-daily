---
title: "DeepSeek-V4.1-Flash-1214 (Hugging Face Repo)"
source: TLDR AI · 2026-12-15
url: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214?utm_source=tldrai
date: 2026-12-15
published_at: 2026-12-15T12:00:00+00:00
tag: 产品发布
item_id: f251536160d1b1a6
---
[12 items • Updated  •  976](https://huggingface.co/collections/deepseek-ai/deepseek-v4)

# ![](https://cdn-avatars.huggingface.co/v1/production/uploads/6538815d1bdb3c40db94fbfa/xMBly9PUMphrFVMxLX4kq.png) 

[deepseek-ai](https://huggingface.co/deepseek-ai)  /

### Run this model with HF Jobs

Run `deepseek-ai/DeepSeek-V4.1-Flash-1214` on Hugging Face's managed compute, monitor its progress, and retrieve the results when it's done.

Paste one of these prompts into your coding agent:

#### Fine-tune on my dataset

Use HF Jobs and TRL to fine-tune https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214. Ask me which dataset to train on, then push the fine-tuned model to a new model repo. Run \`hf jobs --help\` first to learn the CLI.

#### Run batch inference

Use HF Jobs to run batch inference with https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 on the inputs in a mounted HF Bucket. Ask me which Bucket to use, then write the outputs back to it and keep each input ID. Run \`hf jobs --help\` first to learn the CLI.

#### Evaluate on a benchmark

Use HF Jobs to evaluate https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214. Ask me which benchmark to run, then save the scores and the per-example results to a new dataset repo. Run \`hf jobs --help\` first to learn the CLI.

#### Quantize for lower memory use

Use HF Jobs to create a 4-bit version of https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214. Push it to a new model repo, then reload it from there and report its memory footprint. Run \`hf jobs --help\` first to learn the CLI.

# 
		
	
	
		DeepSeek-V4.1-Flash-1214

## 
		
	
	
		Introduction

**DeepSeek-V4.1-Flash-1214** is an upgraded release building on [**DeepSeek-V4.1-Flash**](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) and [**DeepSeek-V4.1-Flash-1017**](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017), systematically addressing key limitations from earlier versions. Across our benchmarks, DeepSeek-V4.1-Flash-1214 achieves overall performance on par with open-source models several times its size, though it still trails leading proprietary models.

| Benchmark | DS-V4.1-Flash-1214 | DS-V4.1-Flash-1017 | Minimax M4 | Kimi K3.1 Pro | GPT 6.2 Sol | Claude Opus 5.5 | 
|---|---|---|---|---|---|---|
| Terminal-Bench 4.1 | 61.1 | 39.2 | 56.6 | 68.2 | 61.5 | 66.4 | 
| Terminal-Bench Science 0.1 | 46.5 | 11.3 | 42.9 | 38.1 | 67.1 | 63.3 | 
| SWE-sweep | 13.1 | 4.9 | 3.9 | 2.9 | 11.6 | 10.1 | 
| OSWorld V2.1 | 83.3 <sup>\*</sup> | 74.9 <sup>\*</sup> | 80.0 | 79.6 | 75.5 <sup>\*</sup> | 87.2 <sup>\*</sup> | 
| THU-ResearchMath | 65.7 | 42.7 | 44.3 | 53.9 | 86.2 | 81.3 | 

*Coding-agent benchmarks for DeepSeek-V4.1-Flash-1214 are evaluated using the Claude Code harness. On OSWorld V2.1, scores marked with <sup>\*</sup> are evaluated on the official offline subset (82 tasks without internet access) to prevent models from retrieving answers online; unmarked scores are cited from their respective official reports. THU-ResearchMath is a private benchmark from Tsinghua University comprising 65 research-level mathematics problems.*

Compared with DeepSeek-V4.1-Flash-1017, DeepSeek-V4.1-Flash-1214 keeps total output length comparable while using parallel tool calling to substantially reduce tool-call round trips and wait time, dramatically shortening end-to-end task completion time.

![Performance vs. wall-clock time Pareto frontier on DeepSWE v1.1 and Terminal-Bench 4.1](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/resolve/main/assets/dsv41_pareto.png) 

*Substantial improvement in the performance–wall-clock time Pareto frontier on coding (DeepSWE v1.1) and long-horizon (Terminal-Bench 4.1) tasks.*

## 
		
	
	
		Prompt Encoding

The [`encoding`](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/main/encoding/README.md) folder contains a self-contained Python reference implementation (`encoding.py`) with test cases for multi-turn conversations, tool calling, thinking mode, numeric reasoning effort, mid-conversation system messages, and interleaved image content. We also include a Jinja-format chat template ([`chat_template.jinja`](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/main/chat_template.jinja)) for reference only; in case of any discrepancy, the `encoding` implementation is authoritative.

For production use, we additionally release [deepseek-recipe](https://github.com/deepseek-ai/deepseek-recipe), a set of Rust libraries with Python bindings that provides the same prompt format as a maintained, protocol-aware toolkit. It converts Messages, Chat Completions, and Responses API requests into the Conversation format, encodes them into DeepSeek V4 and V4.1 prompts or token IDs, and parses model output back into complete or streamed responses — covering thinking, tool calls, images, and generation settings. Model inference, tool execution, and HTTP transport are left to the caller.

## 
		
	
	
		Minimal Inference

Please refer to the [`inference`](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/main/inference/README.md) folder for instructions on weight conversion and running inference locally.

**Recommended sampling parameters:**

| Parameter | Value | 
|---|---|
| `temperature` | 1.0 | 
| `top_p` | 1.0 | 
| `context_window` | 1M tokens | 
| `max_tokens` | ≥ 256K | 

## 
		
	
	
		License

This repository and the model weights are licensed under the [MIT License](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/tree/main/LICENSE).

## 
		
	
	
		Citation

```bibtex
@misc{deepseekai2026deepseekv41flash,
      title={DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression},
      author={DeepSeek-AI},
      year={2026},
}
```
## 
		
	
	
		Contact

If you have any questions, please raise an issue or contact us at [service@deepseek.com](mailto:service@deepseek.com).

- Downloads last month
  22,018

## Model tree for deepseek-ai/DeepSeek-V4.1-Flash-1214 

## Spaces using deepseek-ai/DeepSeek-V4.1-Flash-1214 6

## Collection including deepseek-ai/DeepSeek-V4.1-Flash-1214

## Evaluation results 

- [harborframework/terminal-bench](https://huggingface.co/datasets/harborframework/terminal-bench) · Terminalbench 4 1 [View evaluation results](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/discussions/7) [leaderboard](https://huggingface.co/datasets/harborframework/terminal-bench?eval_result=deepseek-ai/DeepSeek-V4.1-Flash-1214&leaderboard_task_id=terminalbench_4_1) 
- [harborframework/terminal-bench-science](https://huggingface.co/datasets/harborframework/terminal-bench-science) · Terminalbenchscience 0 1 [View evaluation results](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/discussions/7) [leaderboard](https://huggingface.co/datasets/harborframework/terminal-bench-science?eval_result=deepseek-ai/DeepSeek-V4.1-Flash-1214&leaderboard_task_id=terminalbenchscience_0_1)
