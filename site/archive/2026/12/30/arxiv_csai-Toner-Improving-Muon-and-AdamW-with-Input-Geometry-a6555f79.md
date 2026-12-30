---
title: "Toner: Improving Muon and AdamW with Input Geometry"
source: ArXiv cs.AI
url: https://arxiv.org/abs/2612.47176v1
date: 2026-12-30
published_at: 2026-12-29T18:55:38+00:00
tag: 论文研究
item_id: a6555f79d83ca819
---
# Computer Science > Machine Learning

\[Submitted on 29 Dec 2026\]

# Title:Toner: Improving Muon and AdamW with Input Geometry

[View PDF](https://arxiv.org/pdf/2612.47176v1)

[HTML (experimental)](https://arxiv.org/html/2612.47176v1)

> Abstract:In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW do not explicitly account for this input geometry. We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the original weights. Applied to Muon (MuonT), this places inverse powers of the input second moment before and after orthogonalization, paired with weight decay shaped by the outer factor. Although the coordinate derivation uses equal exponents on both sides, the inner and outer factors play distinct roles: the inner factor primarily reorients the update, while the outer factor rescales output changes along each input direction. Decoupling the two exponents to use stronger inner than outer preconditioning works markedly better in practice. The same preconditioning rule extends to AdamW (AdamT) with equal exponents. Across Marin and modded-nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on their base optimizers, with larger gains at larger batch sizes. At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at the same token budget.

## Submission history

From: Mohamad Amin Mohamadi \[
[view email](https://arxiv.org/show-email/071cd3f8/2612.47176)\]

**\[v1\]**Tue, 29 Dec 2026 18:55:38 UTC (1,227 KB)

[Full-text links:]

## Access Paper:

![license icon](https://arxiv.org/icons/licenses/by-4.0.png)

[view license](http://creativecommons.org/licenses/by/4.0/)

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

IArxiv Recommender
              *([What is IArxiv?](https://iarxiv.org/about))*

# arXivLabs: experimental projects with community collaborators

arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.

Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.

Have an idea for a project that will add value for arXiv's community? [**Learn more about arXivLabs**](https://info.arxiv.org/labs/index.html).
