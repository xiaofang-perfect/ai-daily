---
title: "Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory"
source: ArXiv cs.AI
url: https://arxiv.org/abs/2612.51103v1
date: 2027-01-01
published_at: 2026-12-31T18:36:50+00:00
tag: 论文研究
item_id: 34d21b3b03d8e904
---
# Computer Science > Machine Learning

\[Submitted on 31 Dec 2026\]

# Title:Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory

[View PDF](https://arxiv.org/pdf/2612.51103v1)

[HTML (experimental)](https://arxiv.org/html/2612.51103v1)

> Abstract:A deployed language model stays fixed, whereas the libraries and facts it was trained on continue to change. We ask what continued training from a store of versioned facts must contain for a model to retain prior knowledge, to learn that a fact has changed, and to apply the change. In our tests, retaining prior knowledge was the most tractable requirement. When replay covered the earlier facts, forgetting fell from 50 to 94% without replay to 4 to 18% with it, on every base we tried from 7B to a 397B mixture-of-experts model (in these runs replay repeats the phase-1 training rows verbatim). On one instrument, rows rendered from the store's current facts through unseen templates held forgetting within a pre-registered 5-point margin of kept-row replay (5.0% against 3.1%) and returned the old value on 4% of changed facts against 26% when superseded rows stayed in replay. Learning a change proved harder. For renamed APIs, omitting the old name from replay did not teach the new one, so it took a stated correction. The model learned whatever pairing was written (deliberately wrong ones included) in the direction written. Trained models ranked the new call first far more often than they wrote it, so applying the change proved harder still. Of the interventions tested, only procedural code examples raised the executable pass rate, which stayed at 7 to 17% on synthesis tasks. Reading the store at question time matched or exceeded the trained weights on a 31-night stream of Wikidata edits, and a shared store carried two simulated contributors' repairs to tasks that needed both. A trained adapter did better on other contributors' single facts (95.1% against 86.9%) and on supersession probes when the store served only current rows (17 against 8 of 35). The update experiments use Llama-3.1-8B and Qwen2.5-7B at 4 bits with LoRA, pre-registered protocols and a deterministic scorer.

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
