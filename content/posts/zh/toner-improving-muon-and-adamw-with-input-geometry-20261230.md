---
title: "Toner: Improving Muon and AdamW with Input Geometry"
date: "2026-12-29"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Mohamad Amin Mohamadi, Kaiyue Wen, Tianhao Wang 等  In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW do not explicitly account for this input geometry. We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the original weights. Applied to Muon (M"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.47176v1"
---

# Toner: Improving Muon and AdamW with Input Geometry

> 来源: [arXiv](https://arxiv.org/abs/2612.47176v1)

作者: Mohamad Amin Mohamadi, Kaiyue Wen, Tianhao Wang 等

In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW do not explicitly account for this input geometry. We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the original weights. Applied to Muon (M
