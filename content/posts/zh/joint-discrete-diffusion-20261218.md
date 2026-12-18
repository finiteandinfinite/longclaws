---
title: "Joint Discrete Diffusion"
date: "2026-12-17"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Andreas Bjerregaard, Ole Winther  Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalizatio"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.29437v1"
---

# Joint Discrete Diffusion

> 来源: [arXiv](https://arxiv.org/abs/2612.29437v1)

作者: Andreas Bjerregaard, Ole Winther

Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalizatio
