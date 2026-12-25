---
title: "NVIDIA/NOCA"
source: GitHub Trending
url: https://github.com/NVIDIA/NOCA
date: 2026-12-25
published_at: 2026-12-25T08:30:58.574752+00:00
tag: 工具开源
item_id: 52aa0f65fbdfb042
---
**[Docs](https://nvidia-noca.docs.buildwithfern.com/noca/docs/overview)  · 
  [Quick Start](https://nvidia-noca.docs.buildwithfern.com/noca/docs/quickstart)  · 
  [CLI Reference](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md)  · 
  [Examples](https://github.com/NVIDIA/NOCA/blob/main/examples/demos/README.md)  · 
  [Paper](https://arxiv.org/abs/2612.29645)  · 
  [Blog](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope)  · 
  [Security](https://github.com/NVIDIA/NOCA/blob/main/SECURITY.md)**
  

**NOCA** is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applications, browsers and terminals. Use it to run a task on an isolated target machine, vary the models used for planning and execution, and inspect tool approvals, recorded actions and outcomes.

NOCA provides the agent and tools to configure, run, and inspect experiments. [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) provides the sandbox the agent runs in, with runtime controls for filesystem and network access. The target machine is separate from the agent sandbox; its controllers act through the target user's session.

## cli-demo.mp4

<sub>An example experiment with eight VMs, eight sandboxes and eight tasks running in parallel, scripted from one terminal.</sub>

Start with the [quickstart](https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/docs/quickstart/index.mdx) to set up NOCA, run your first task, and inspect its answer and recorded actions. Then choose a task from the [repeatable examples](https://github.com/NVIDIA/NOCA/blob/main/examples/demos/README.md).

- **Security controls:** study how sandbox policies, credential separation and tool approvals constrain agent access and actions.
- **Planning and execution:** investigate how agents turn natural-language goals into actions across graphical applications, browsers and shells.
- **Model configurations:** compare models used for planning, execution and assessment.
- **Task analysis:** inspect recorded actions, intermediate state and outcomes to study agent behavior and failure cases.

The code, setup guides and example runs support experimentation and evaluation.

These results come from NOCA runs with the models listed below. For OSWorld, the first percentage shows the share of tasks completed in full. The percentage in parentheses includes partial credit.

| Benchmark | Model | Tasks | Metric | Result | 
|---|---|---|---|---|
| OSWorld 1.0 | Claude Opus 5.5 | 360 | Full success (partial credit) | **88.1% (90.8%)** | 
| OSWorld 2.1 | Claude Opus 5.5 | 108 | Full success (partial credit) | **44.4% (83.0%)** | 
| WebArena-Verified | Claude Opus 5.5 | 678 of 812 | Pass rate | **76.4%** | 
| MyPCBench | Claude Opus 4.8 | 184 | Perfect tasks | **63.6%** | 
| MyPCBench | GPT-5.6-sol | 184 | Perfect tasks | **60.3%** | 
| WeaveBench | Claude Opus 4.7 | 114 | Pass rate (score ≥ 0.80) | **42.1%** | 

| Component | What it does | Start here | 
|---|---|---|
| **CLI** (Go) | Creates and manages VMs and agent sandboxes, routes model requests, and starts and monitors tasks. | [CLI documentation](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md) | 
| **Agent** (Python) | Experimental planning, tool execution and result assessment with computer, browser and terminal tools. Runs inside an [OpenShell](https://github.com/NVIDIA/OpenShell) sandbox. | [`agent/`](https://github.com/NVIDIA/NOCA/blob/main/agent) and [agent documentation](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/README.md) | 
| **VM services** | HTTPS services on the target machine that let the agent control its screen, browser and terminal. Published as GitHub release archives and installed by the CLI. | [VM usage](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md#vm-usage) | 
| **Documentation site** | Setup guides, architecture notes and CLI reference, built with Fern from `hosted_docs/`. | [`hosted_docs/`](https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/README.md) | 

1. You or your automation run CLI commands. The CLI provisions a target VM (Multipass, or your own machine over SSH) and starts the computer, browser and terminal services on it.
2. The CLI creates an OpenShell sandbox from the agent image and links it to the VM.
3. The agent in the sandbox calls the VM's services over HTTPS and asks the model endpoint you configured what to do next. The CLI's router keeps provider credentials out of the sandbox.
4. Task state and execution events are saved for inspection. You can read logs, respond to input requests, review tool approvals and control task execution through the CLI.

See the [architecture overview](https://github.com/NVIDIA/NOCA/blob/main/docs/architecture.md) and the [agent architecture](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/architecture.md) for details.

Follow the [quickstart](https://github.com/NVIDIA/NOCA/blob/main/hosted_docs/docs/quickstart/index.mdx) to set up NOCA, run a desktop observation task and inspect the answer and event log.

After that, choose a task from the [repeatable examples](https://github.com/NVIDIA/NOCA/blob/main/examples/demos/README.md). The landing page explains what each example does and links to its task prompt, input files, setup, model settings, and expected result.

For example, the photo colour-grading task applies the style of an original/edited reference pair to another image.

The agent is a Python package in [`agent/`](https://github.com/NVIDIA/NOCA/blob/main/agent), built on [Pydantic AI](https://ai.pydantic.dev). It is published as the container image `ghcr.io/nvidia/noca`, which the CLI pulls and verifies when it creates a sandbox.

- **Agent roles:** a planner proposes steps, executors act through computer, browser or terminal tools, and an assessor evaluates results against task requirements.
- **Approvals and feedback:** configurable tool approvals and input requests let a researcher inspect actions and provide feedback during a run.
- **Model configuration:** planning and execution roles can use different OpenAI-compatible endpoints. The assessor uses the planner model configuration. No model weights are bundled.
- **Tool access:** connect tools from [MCP servers](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/guides/mcp.md), or send direct controller requests without a model in [Lite mode](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/guides/lite.md).

To run the agent on its own, follow the [agent README](https://github.com/NVIDIA/NOCA/blob/main/agent/README.md).

A real OSWorld 2.1 run of the same colour-grading task is available in the [NOCA traces dataset](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces). Task `061` in run `weekly-2.1-full-20261119T234636Z-c15bb5c` used agent revision `c15bb5c`. This is a recorded benchmark run, not output from the quickstart or a run of the current release. Dataset access is currently restricted.

At prediction 7, the [trajectory](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces/blob/main/osworld-v2/weekly-2.1-full-20261119T234636Z-c15bb5c/runs-a1/061-a1/20261120T090812549453Z/tasks/061/runs/20261120T090812801659Z/tasks/061/traj.jsonl) records a terminal action that saves the edited photo and checks the file. Selected output from that action, which returned code `0`:

```text
-rw-r--r-- 1 user user 8640099 Nov 20 17:14 IMG_7318_edited.jpg
JPEG (6048, 8064) RGB 596
```
Selected fields from the same run's [summary](https://huggingface.co/datasets/ssam12345/OSWorld-NOCA-Traces/blob/main/osworld-v2/weekly-2.1-full-20261119T234636Z-c15bb5c/runs-a1/061-a1/20261120T090812549453Z/tasks/061/runs/20261120T090812801659Z/tasks/061/summary.json):

```
{
  "score": 1.0,
  "predictions": 25,
  "agent_status": "succeeded",
  "terminal_commands": 7,
  "used_requests": 27
}
```
The summary reports task completion and the benchmark score. This run used terminal operations as well as desktop interactions. For your own runs, inspect [task events](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/guides/budgets-and-audit.md#audit-traces), the result and saved artifacts.

Each recording shows an individual NOCA run, sped up to about three minutes with the steps captioned on screen. Results depend on the configured model, task and target environment.

From a single street photo, the agent reads the signs, matches the scene in Google Street View and returns the coordinates.

## champaign.mp4

It plans a multi-leg rail journey on a booking site while following the traveler's constraints on dates, transfers and cost.

## train.mp4

It watches a reference video of a CAD session, then reproduces the part in SolveSpace and saves it.

## 3d-part.mp4

It works through review comments in a shared LaTeX project while other authors are editing.

## overleaf.mp4

In KiCad, it adds the missing analog front-end chip, wires it into the schematic and routes the copper on the board.

## circuit-board.mp4

| Topic | Where | 
|---|---|
| CLI commands, configuration, sandboxes and VMs | [CLI documentation](https://github.com/NVIDIA/NOCA/blob/main/docs/cli/README.md) | 
| Agent install, configuration and architecture | [Agent documentation](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/README.md) | 
| CLI architecture and task protocol | [Architecture](https://github.com/NVIDIA/NOCA/blob/main/docs/architecture.md), [CLI protocol](https://github.com/NVIDIA/NOCA/blob/main/docs/cli-protocol-spec.md) | 
| MCP servers in sandboxes | [MCP support](https://github.com/NVIDIA/NOCA/blob/main/docs/mcp-support.md) | 
| Signed agent images | [Signed agent](https://github.com/NVIDIA/NOCA/blob/main/docs/signed-agent.md) | 
| Credential storage, SSH and file transfer | [Credential storage](https://github.com/NVIDIA/NOCA/blob/main/docs/credential-storage.md), [SSH transport](https://github.com/NVIDIA/NOCA/blob/main/docs/ssh-transport.md), [VM transfer](https://github.com/NVIDIA/NOCA/blob/main/docs/vm-transfer.md) | 
| Dev container and local CI | [Dev container](https://github.com/NVIDIA/NOCA/blob/main/docs/dev-container.md), [Local GitHub Actions](https://github.com/NVIDIA/NOCA/blob/main/docs/local-github-actions.md) | 

If you use NOCA in your research, please cite [our paper](https://arxiv.org/abs/2612.29645).

```
@article{li2026noca,
  title = {{NVIDIA-Labs Open Computer Agent (NOCA)}: Secure, Scalable Computer Use},
  author = {Li, Xuelin and Pillai, Abhishek and Nayak, Samir Kumar and Chen, Yuan and
            Shrimali, Samyak and Somayajula, Sanjana and Fu, Michael and Murphy, Kris and Sessions, Nicola},
  journal = {arXiv preprint arXiv:2612.29645},
  year = {2026},
  url = {https://arxiv.org/abs/2612.29645}
}
```
- **Bugs and feature requests:** [GitHub Issues](https://github.com/NVIDIA/NOCA/issues). See [SUPPORT.md](https://github.com/NVIDIA/NOCA/blob/main/SUPPORT.md) for what we can help with.
- **Security vulnerabilities:** follow [SECURITY.md](https://github.com/NVIDIA/NOCA/blob/main/SECURITY.md). Do not open a public issue.
- **Contributing, conduct and governance:** [CONTRIBUTING.md](https://github.com/NVIDIA/NOCA/blob/main/CONTRIBUTING.md), [CODE\_OF\_CONDUCT.md](https://github.com/NVIDIA/NOCA/blob/main/CODE_OF_CONDUCT.md), [GOVERNANCE.md](https://github.com/NVIDIA/NOCA/blob/main/GOVERNANCE.md) and [MAINTAINERS.md](https://github.com/NVIDIA/NOCA/blob/main/MAINTAINERS.md).

Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.

NVIDIA-authored project code is licensed under the Apache License 2.0; see [LICENSE](https://github.com/NVIDIA/NOCA/blob/main/LICENSE). Third-party components retain their own license terms.

| Source or collection | Component | License terms | License and notice files | 
|---|---|---|---|
| [`agent/`](https://github.com/NVIDIA/NOCA/blob/main/agent) | NOCA Python agent source | Apache-2.0 for NVIDIA-authored code; dependencies retain their own terms | [`agent/LICENSE`](https://github.com/NVIDIA/NOCA/blob/main/agent/LICENSE), [`agent/NOTICE`](https://github.com/NVIDIA/NOCA/blob/main/agent/NOTICE), and [agent dependency scope](https://github.com/NVIDIA/NOCA/blob/main/THIRD_PARTY_NOTICES.md#agent-source) | 
| [`3p_agents/codex/`](https://github.com/NVIDIA/NOCA/blob/main/3p_agents/codex/README.md) | Local Codex harness and image build | Apache-2.0 for the harness and OpenAI Codex CLI; incorporated components retain their terms | [Codex third-party notices](https://github.com/NVIDIA/NOCA/blob/main/3p_agents/codex/THIRD_PARTY_NOTICES.md), retained upstream LICENSE and NOTICE | 
| [`internal/vmdashboard/assets/vendor/novnc/`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc) | noVNC 1.6.0 and incorporated DES code | MPL-2.0, BSD-2-Clause, and BSD-3-Clause | [`LICENSE.txt`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/LICENSE.txt), [`LICENSE.MPL-2.0`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.MPL-2.0), [`LICENSE.BSD-2-Clause`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.BSD-2-Clause), [`LICENSE.BSD-3-Clause`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/docs/LICENSE.BSD-3-Clause), and retained copies under [`third_party/licenses/vendor/noVNC/`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/vendor/noVNC) | 
| [`internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako) | pako | MIT | [`internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/LICENSE`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/lib/vendor/pako/LICENSE) and retained copy [`third_party/licenses/vendor/noVNC/LICENSE.pako-MIT`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/vendor/noVNC/LICENSE.pako-MIT) | 
| Generated noVNC bundle | Babel helpers | MIT | [`internal/vmdashboard/assets/vendor/novnc/licenses/babel/LICENSE`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/licenses/babel/LICENSE) and retained copy [`third_party/licenses/vendor/babel/LICENSE`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/vendor/babel/LICENSE) | 
| Generated noVNC bundle | regenerator-runtime | MIT | [`internal/vmdashboard/assets/vendor/novnc/licenses/regenerator-runtime/LICENSE`](https://github.com/NVIDIA/NOCA/blob/main/internal/vmdashboard/assets/vendor/novnc/licenses/regenerator-runtime/LICENSE) and retained copy [`third_party/licenses/vendor/regenerator-runtime/LICENSE`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/vendor/regenerator-runtime/LICENSE) | 
| [`third_party/licenses/go-stdlib/go1.26.12/`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/go-stdlib/go1.26.12) | Go 1.26.12 runtime and standard library | BSD-3-Clause and additional permissive notices | [`LICENSE`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/go-stdlib/go1.26.12/LICENSE), [`PATENTS`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/go-stdlib/go1.26.12/PATENTS), and [`THIRD_PARTY_NOTICES`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/go-stdlib/go1.26.12/THIRD_PARTY_NOTICES) | 
| [`third_party/licenses/go/`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/go) | Versioned Go modules listed in [`THIRD_PARTY_DEPENDENCIES.csv`](https://github.com/NVIDIA/NOCA/blob/main/THIRD_PARTY_DEPENDENCIES.csv) | Per component: MIT, BSD-2-Clause, BSD-3-Clause, or Apache-2.0 | Retained `LICENSE`, `LICENSE.txt`, `NOTICE`, `PATENTS`, and license-declaration `README.md` files in the versioned module directories | 
| [`third_party/licenses/npm/`](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/npm) | `eval`, `format`, `khroma`, `require-like`, minimatch, and its matcher and brace-expansion dependencies | MIT and BlueOak-1.0.0, per component | Retained upstream license files or README declarations in each versioned package directory | 
| [Shared package licenses](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/README.md) | Python, Rust, native, and Ubuntu package notices used by the controllers and agent image | Per-component terms, including GPL/LGPL, runtime exceptions, and Microsoft runtime terms | [Combined summary](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/SUMMARY.csv), retained notices grouped by package/version, and source provenance | 
| [Artifact inventories](https://github.com/NVIDIA/NOCA/blob/main/third_party/inventories/README.md) | Inspected controller archives and Ubuntu 24.04 agent image additions | Component and platform scope is recorded for each artifact | Archive/image identities, original source and member paths, source-delivery records, and open review items | 

See [THIRD\_PARTY\_NOTICES.md](https://github.com/NVIDIA/NOCA/blob/main/THIRD_PARTY_NOTICES.md) for attribution and distribution scope, [third\_party/licenses/README.md](https://github.com/NVIDIA/NOCA/blob/main/third_party/licenses/README.md) for the retained-license index, and [THIRD\_PARTY\_NPM\_DEPENDENCIES.csv](https://github.com/NVIDIA/NOCA/blob/main/THIRD_PARTY_NPM_DEPENDENCIES.csv) for the complete documentation dependency inventory. Public-release preparation is tracked in [OPEN\_SOURCE\_CHECKLIST.md](https://github.com/NVIDIA/NOCA/blob/main/OPEN_SOURCE_CHECKLIST.md).

NOTICE AND DISCLAIMER: This software automatically retrieves, accesses or interacts with external materials. Those retrieved materials are not distributed with this software and are governed solely by separate terms, conditions and licenses. You are solely responsible for finding, reviewing and complying with all applicable terms, conditions, and licenses, and for verifying the security, integrity and suitability of any retrieved materials for your specific use case. This software is provided "AS IS", without warranty of any kind. The author makes no representations or warranties regarding any retrieved materials, and assumes no liability for any losses, damages, liabilities or legal consequences from your use or inability to use this software or any retrieved materials. Use this software and the retrieved materials at your own risk.

Automatic NVIDIA retrievals include [OpenShell releases](https://github.com/NVIDIA/OpenShell/releases),
[NOCA agent images](https://github.com/NVIDIA/NOCA/pkgs/container/noca),
and [NOCA services release archives](https://github.com/NVIDIA/NOCA/releases).
The agent image build uses `nvcr.io/nvidia/base/ubuntu:24.04` from NVIDIA's registry.
Configured model providers, MCP servers, and remote services retain their own
terms. See [agent container publishing evidence](https://github.com/NVIDIA/NOCA/blob/main/agent/docs/container-publishing.md)
for the image's base, source delivery, and attribution locations.
