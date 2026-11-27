---
layout: page
permalink: /publications/
title: research
description:
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

My research focuses on **tabular foundation models (TFMs)** such as TabPFN and TabICL. These models are pretrained on large collections of synthetic tables. On a new table, they predict by in-context learning. The labeled rows are passed in as context, and predictions come out in a single forward pass with no training on the new data.

In my M.S. thesis, I study TFMs from a statistical point of view. Context selection algorithms pick a small subset of the training rows as context to cut inference cost. I use e-processes, a tool from sequential hypothesis testing, to test whether the contexts such an algorithm produces are as good as the full training data.

Next, I plan to develop TFMs built only on row-wise attention, following models such as [TabSWIFT](https://arxiv.org/abs/2606.07345) (ICML 2026 spotlight). This design keeps prediction performance competitive with state-of-the-art TFMs such as TabPFN and TabICL while making inference faster.

I am also interested in broader machine learning problems on tabular data, including learning from positive and unlabeled data (PU learning), the topic of my first research project, and synthetic data generation for tabular data.

#### Research interests

- Tabular foundation models and in-context learning
- Efficient TFM architectures
- Sequential hypothesis testing and e-processes
- PU learning
- Synthetic data generation for tabular data

<!-- Publications will appear below once entries are added to _bibliography/papers.bib. -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
