---
layout: post
title: "Paper Review: TACO, End-to-End Compression for Tabular Foundation Models"
date: 2026-10-15
description: Notes from my Advanced Deep Learning paper presentation on TACO (ICML 2026 Spotlight).
tags: [tabular-foundation-models, paper-review]
categories: paper-review
related_posts: false
---

_Presented in the Advanced Deep Learning course on October 15, 2026._
[Paper (arXiv 2602.05649)](https://arxiv.org/abs/2602.05649) · [Slides (PDF)]({{ '/assets/pdf/talks/taco_paper_review.pdf' | relative_url }})

<iframe src="{{ '/assets/pdf/talks/taco_paper_review.pdf' | relative_url }}" width="100%" height="520" style="border: 1px solid var(--global-divider-color); border-radius: 8px;" title="TACO paper review slides"></iframe>

### The paper in one line

TACO learns to compress a large training table into a small set of latent rows, so that a tabular foundation model can predict from about 1% of its original context with little loss in accuracy.

### What problem does it solve?

A tabular foundation model (TFM) such as TabPFN reads the whole training set as its context and predicts new rows in one forward pass. The cost of attention grows quadratically with the number of rows, so a 10× larger training set makes inference about 100× slower. KV caching saves computation at prediction time, but the cached keys and values must stay in memory, and with a large context this becomes the new bottleneck.

A natural fix is to shrink the context. Hard selection methods (random subsampling, kNN) keep a subset of real rows. They are simple and interpretable, but every row they drop is lost to the model. TACO asks whether a learned, compressed context can do better.

### Key idea

TACO splits the model into two Transformers that are trained together.

- **Compressor.** It takes the N training rows and a set of K learnable dummy rows (K ≪ N). Through 12 blocks of column-wise and row-wise attention, the dummy rows gather information from the training data and become a compact latent context.
- **Predictor.** It predicts the test rows using only this small latent context.

Both parts are optimized end-to-end on the final prediction loss, so the compressor learns to keep what matters for prediction, not what best reconstructs the data.

Main results from the paper.

- On 26 TabArena classification datasets, TACO at a 1% compression rate reaches a mean ROC-AUC of 0.855, compared with 0.862 for the same predictor using the full context. Across rates from 1% to 16%, the mean stays between 0.855 and 0.858.
- In repeated prediction on the same training data, TACO (1%) is about 94× faster than the full-context predictor without a KV cache and about 37× faster with one, and it uses 549 MB of GPU memory instead of 22.45 GB.
- Training the predictor jointly beats freezing it, and the learned context beats random and kNN selection, with the largest gap under strong compression (1–2%).

### My thoughts

- **The speedup is amortized.** The first prediction pays for running the compressor, and the large gains appear when many predictions reuse the same compressed context. For a one-off prediction on a new table, the trade-off is less clear, and the paper notes that inference still costs more than classical models such as XGBoost.
- **How small is small enough?** The compression rate is fixed in advance, and the evidence that 1% is enough comes from the mean ROC-AUC over 26 datasets. Whether a compressed context is sufficient for a particular dataset is a statistical question in its own right. This is closely related to the question I study in my own research, testing whether a reduced context is as good as the full training data.
- **Interpretability.** Selected rows are real observations that can be inspected. TACO's latent rows cannot, which matters in settings where users need to understand what the model relied on.
