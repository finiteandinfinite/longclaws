---
title: "Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE"
date: "2026-12-22"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Chongjun Tu, Wei Cheng, Peng Ye 等  Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained M"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.37744v1"
---

# Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE

> 来源: [arXiv](https://arxiv.org/abs/2612.37744v1)

作者: Chongjun Tu, Wei Cheng, Peng Ye 等

Mixture-of-experts (MoE) models activate few experts per token yet keep all routed experts in memory, so one fixed checkpoint cannot serve diverse memory budgets. Training separate checkpoints per tier multiplies storage, whereas width-sliced supernets distort pretrained projections, one-shot pruners break reasoning closure, and conventional joint distillation can disrupt correct predictions at smaller budgets. We present Nested-MoE, a lightweight two-stage framework that adapts one pretrained M
