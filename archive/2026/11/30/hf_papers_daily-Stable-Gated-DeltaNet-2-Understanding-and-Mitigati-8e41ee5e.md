---
title: "Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability"
source: HuggingFace Daily Papers · 2026-11-29
url: https://arxiv.org/abs/2611.34051
date: 2026-11-30
published_at: 2026-11-29T12:00:00+00:00
tag: 论文研究
item_id: 8e41ee5edbfe6007
---
# Computer Science > Computation and Language

\[Submitted on 25 Nov 2026 ([v1](https://arxiv.org/abs/2611.34051v1)), last revised 26 Nov 2026 (this version, v2)\]

# Title:Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability

[View PDF](https://arxiv.org/pdf/2611.34051)

[HTML (experimental)](https://arxiv.org/html/2611.34051v2)

> Abstract:Linear attention offers an efficient solution for long-sequence modeling via linear complexity and fixed-size recurrent states. Gated DeltaNet-2 (GDN-2) introduces independent channel-wise control over erasure and writing, enhancing state-update expressiveness and in-context retrieval, yet it suffers from training failures during long-context training. We trace these failures to the asymmetry between reading and modification directions during erasure, which yields non-normal erase operators whose directional gains accumulate across tokens, triggering exponential state growth even without new writes. To resolve this, we propose Stable GDN-2, employing symmetric erasure to ensure non-expansive state propagation and decay-regulated residual writing to preserve writing flexibility. Theoretically, we establish an $O(\sqrt{T})$ upper bound on recurrent state growth while retaining chunkwise parallel computation. Experiments on \~1.6B parameter models show that Stable GDN-2 achieves stable training alongside improved long-context retrieval. Compared to GDN-2, it boosts the 128K average RULER score by 6.80 points in the recurrent setting and average accuracy across nine downstream tasks by 0.62 points in the hybrid setting.

## Submission history

From: Xichong Zhang \[
[view email](https://arxiv.org/show-email/48b8d120/2611.34051)\]

**[\[v1\]](https://arxiv.org/abs/2611.34051v1)**Wed, 25 Nov 2026 09:30:49 UTC (1,469 KB)

**\[v2\]**Thu, 26 Nov 2026 06:48:22 UTC (1,469 KB)

### Additional Features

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
