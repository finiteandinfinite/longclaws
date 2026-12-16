---
title: "BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget"
date: "2026-12-15"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo 等  Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the "
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.25139v1"
---

# BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget

> 来源: [arXiv](https://arxiv.org/abs/2612.25139v1)

作者: Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo 等

Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the 
