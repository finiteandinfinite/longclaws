---
title: "Sampling a Language Model by Perturbing Its Weights"
date: "2026-12-16"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Akshat Gupta, Alexander Lu, Janice May Lin 等  Language models do not have to be sampled in token space alone. They can also be sampled in weight space. Sampling from a language model usually means drawing tokens from its output distribution while the weights stay fixed. We instead do the reverse: we perturb the weights of a model, in effect drawing an entire model from a distribution of models centered around the original, and always pick its top-1 prediction. We call this process weight-space sampling, and show that the generations using w"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.27227v1"
---

# Sampling a Language Model by Perturbing Its Weights

> 来源: [arXiv](https://arxiv.org/abs/2612.27227v1)

作者: Akshat Gupta, Alexander Lu, Janice May Lin 等

Language models do not have to be sampled in token space alone. They can also be sampled in weight space. Sampling from a language model usually means drawing tokens from its output distribution while the weights stay fixed. We instead do the reverse: we perturb the weights of a model, in effect drawing an entire model from a distribution of models centered around the original, and always pick its top-1 prediction. We call this process weight-space sampling, and show that the generations using w
