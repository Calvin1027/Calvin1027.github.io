---
layout: post
title: "Paper Review: TabSWIFT, an Efficient Tabular Foundation Model with Row-Wise Attention"
date: 2026-11-19
description: Notes from my Advanced Deep Learning paper presentation on TabSWIFT (ICML 2026 Spotlight).
tags: [tabular-foundation-models, paper-review]
categories: paper-review
related_posts: false
---

_Presented in the Advanced Deep Learning course on November 19, 2026._
[Paper (arXiv 2606.07345)](https://arxiv.org/abs/2606.07345) · [Slides (PDF)]({{ '/assets/pdf/talks/tabswift_paper_review.pdf' | relative_url }})

<iframe src="{{ '/assets/pdf/talks/tabswift_paper_review.pdf' | relative_url }}" width="100%" height="520" style="border: 1px solid var(--global-divider-color); border-radius: 8px;" title="TabSWIFT paper review slides"></iframe>

### The paper in one line

TabSWIFT shows that a tabular foundation model built only on row-wise attention, with a few simple additions, can match stronger models that use column-wise attention while running faster.

### What problem does it solve?

Early tabular foundation models such as TabPFN v1 treat each row as one token and apply attention across rows. Recent models such as TabPFN v2, TabICL, and LimiX add column-wise attention to model feature interactions directly. This improves accuracy but adds computational cost. TabSWIFT asks whether a simpler row-wise backbone can be competitive without that extra cost.

### Key idea

TabSWIFT keeps the row-wise backbone and adds three ideas.

- **Register tokens.** Learnable tokens, borrowed from Vision Transformers, are added next to the data rows. They give the model extra space to hold dataset-level information beyond individual rows.
- **Gated attention.** A sigmoid gate on each output dimension controls how much of the attention output is passed on. Attention decides what information to gather, and the gate decides how strongly to use it.
- **Adaptive early exit.** Each layer has a prediction head and an exit head. For each query, the exit head scores whether the current layer's prediction is good enough, and the query stops once the score passes a threshold τ. Easy queries exit early, and hard queries get more layers.

The model is also pretrained in two stages, gradually increasing the size of the synthetic datasets.

Main results from the paper.

- On the TALENT benchmark (188 classification and 100 regression datasets, 15 seeds), TabSWIFT ranks 3rd in classification (after TabICL and LimiX) and 1st in regression by average rank, with no statistically significant gap to the top models.
- It has lower inference time than other TFMs on most datasets even with early exit turned off, although the gap to TabICL narrows on the largest datasets.
- With early exit at τ = 0.99, the average number of layers drops from 24 to 18.16 while accuracy changes only from 0.8398 to 0.8395.

### My thoughts

- **Can we trust the stopping score?** A query exits when its score passes τ, and the paper supports this by comparing accuracy at the average exit depth with full-depth accuracy. That checks the outcome, not the score itself. A calibration check such as the Brier score, or the error rate of the queries that actually exit early, would show whether the score means what it is supposed to mean.
- **Is online inference fast in practice?** Per-query exit is designed for queries that arrive one at a time. Real latency then depends on how much of the support and register computation can be reused across queries. Reporting P50, P95, and P99 latency across support sizes would show whether the efficiency carries over to this setting.
