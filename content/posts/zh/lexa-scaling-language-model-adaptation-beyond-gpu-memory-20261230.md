---
title: "LexA: Scaling Language Model Adaptation Beyond GPU Memory"
date: "2026-12-28"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Woomin Song, JB Kim, Daewon Choi 等  Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexic"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.45385v1"
---

# LexA: Scaling Language Model Adaptation Beyond GPU Memory

> 来源: [arXiv](https://arxiv.org/abs/2612.45385v1)

作者: Woomin Song, JB Kim, Daewon Choi 等

Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexic
