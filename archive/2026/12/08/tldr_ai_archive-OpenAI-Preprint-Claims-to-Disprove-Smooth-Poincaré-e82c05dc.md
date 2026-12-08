---
title: "OpenAI Preprint Claims to Disprove Smooth Poincaré Conjecture (GitHub Repo)"
source: TLDR AI · 2026-12-07
url: https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026?utm_source=tldrai
date: 2026-12-08
published_at: 2026-12-07T12:00:00+00:00
tag: 论文研究
item_id: e82c05dc263c03af
---
OpenAI · December 4, 2026 edition · [Exotic four-spheres and the smooth Poincaré conjecture](https://github.com/openai/math/blob/main/CONTENTS.md#family-381)

The paper constructs smooth homotopy four-spheres that disprove the smooth four-dimensional Poincaré conjecture. In each example, consider the surface formed by $j$ pairs of parallel copies of a fixed torus, with opposite orientations in each pair. As $j$ ranges over the nonnegative integers, these surfaces represent linearly independent classes in the rational skein lasagna module. On the standard sphere, the empty surface spans this module.

Using the [gluing theory for framed Khovanov homology](https://github.com/openai/math/blob/main/preprints/Gluing-sweep-operators-and-skein-width-in-dimension-four-December-4-2026/paper.pdf), the paper shows that every handle decomposition of each example requires both one- and three-handles. Removing an open coordinate ball gives an exotic compact four-ball that cannot embed smoothly in the standard four-sphere. Both obstructions persist under connected sum with any smooth homotopy four-sphere.

The [LaTeX source](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/build/main.tex) and [bibliography](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/build/X-bib.tex) are in the [build directory](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/build). From this manuscript directory, rebuild the [PDF](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) with pdfLaTeX through latexmk.

```
cd build
latexmk -pdf -halt-on-error -interaction=nonstopmode main.tex
cp main.pdf ../paper.pdf
```
```
@misc{OAI:Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026,
  author = {{OpenAI}},
  title = {{Exotic four-spheres detected by Khovanov homology}},
  howpublished = {OpenAI Math Release preprint
                  \href{https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf}{OAI:Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026}},
  year = {2026}
}
```
