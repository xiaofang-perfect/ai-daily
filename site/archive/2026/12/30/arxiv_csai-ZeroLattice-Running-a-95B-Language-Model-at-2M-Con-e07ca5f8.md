---
title: "ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090"
source: ArXiv cs.AI
url: https://arxiv.org/abs/2612.47041v1
date: 2026-12-30
published_at: 2026-12-29T17:50:29+00:00
tag: 论文研究
item_id: e07ca5f84cffb709
---
# Computer Science > Neural and Evolutionary Computing

\[Submitted on 29 Dec 2026\]

# Title:ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090

[View PDF](https://arxiv.org/pdf/2612.47041v1)

[HTML (experimental)](https://arxiv.org/html/2612.47041v1)

> Abstract:Mistral 5 Nano is a 95.2B-parameter language model that needs 58 GB in native 4-bit precision--nearly twice the 32 GB memory of a consumer RTX 5090. Spilling weights to system RAM collapses speed to 3.3 tok/s. Yet shrinking the routed Mixture-of-Experts weights alone misses the bigger problem: 87.7% of the bytes read per token are non-MoE, while Python overhead, KV-cache growth, and recurrent-state rollback keep the GPU waiting. We present ZeroLattice, a standalone C++20 and CUDA engine that keeps the entire 95B model inside 32 GB of VRAM with zero host weight offload under a locked 420 W power cap. It combines mixed-precision compression with two-stream execution, fast vocabulary screening, 2-bit sparse KV compression backed by Linux hugepage and NVMe tiers, and a compressed speculative drafter with exact recurrent rollback. On stock clocks, ZeroLattice reaches 320-333 tok/s raw decode (1.58-1.64x vs. [this http URL](http://llama.cpp)), 10k tok/s prefill, 1,830 tok/s bit-exact code edits, and 2M-token single-GPU context residency. Across public benchmarks it scores 93.33% on AIME 2025, 89.33% on LiveCodeBench v6, resolves 39/50 first-pass (41/50 post-retry) on SWE-bench Verified faster than [this http URL](http://llama.cpp), and completes 3,382 zero-error requests in a 25-minute soak. We release the open v1.0.0 engine, kernels, weights, and reproducible benchmarks.

[Full-text links:]

## Access Paper:

![license icon](https://arxiv.org/icons/licenses/by-4.0.png)

[view license](http://creativecommons.org/licenses/by/4.0/)

### Additional Features

### Current browse context:

cs.NE

### References & Citations

Loading...

### Bookmark

![BibSonomy](https://arxiv.org/static/browse/0.3.4/images/icons/social/bibsonomy.png) 

![Reddit](https://arxiv.org/static/browse/0.3.4/images/icons/social/reddit.png) 

# Bibliographic and Citation Tools

Bibliographic Explorer *([What is the Explorer?](https://info.arxiv.org/labs/showcase.html#arxiv-bibliographic-explorer))*

Connected Papers *([What is Connected Papers?](https://www.connectedpapers.com/about))*

Litmaps *([What is Litmaps?](https://www.litmaps.co/))*

scite Smart Citations *([What are Smart Citations?](https://www.scite.ai/))*

# Code, Data and Media Associated with this Article

alphaXiv *([What is alphaXiv?](https://alphaxiv.org/))*

CatalyzeX Code Finder for Papers *([What is CatalyzeX?](https://www.catalyzex.com))*

DagsHub *([What is DagsHub?](https://dagshub.com/))*

Gotit.pub *([What is GotitPub?](http://gotit.pub/faq))*

Hugging Face *([What is Huggingface?](https://huggingface.co/huggingface))*

ScienceCast *([What is ScienceCast?](https://sciencecast.org/welcome))*

# Demos

# Recommenders and Search Tools

Influence Flower *([What are Influence Flowers?](https://influencemap.cmlab.dev/))*

CORE Recommender *([What is CORE?](https://core.ac.uk/services/recommender))*

# arXivLabs: experimental projects with community collaborators

arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.

Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.

Have an idea for a project that will add value for arXiv's community? [**Learn more about arXivLabs**](https://info.arxiv.org/labs/index.html).
