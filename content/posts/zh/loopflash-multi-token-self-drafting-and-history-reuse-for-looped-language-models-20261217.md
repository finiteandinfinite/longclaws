---
title: "LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models"
date: "2026-12-16"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Wenshuai Yao, Yuannuo Feng, Yizhe Chen 等  Looped Transformers increase effective depth by applying the same layers repeatedly to each token. A prediction from an early loop lets the model start processing the next token while later loops finish the current one. Predicting several tokens at once could hide more decoding latency, but an early error invalidates every subsequent prediction along the same path. We introduce LoopFlash, a self-speculative decoder that applies trained low-rank adapters only at temporary noise positions, enablin"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.26350v1"
---

# LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models

> 来源: [arXiv](https://arxiv.org/abs/2612.26350v1)

作者: Wenshuai Yao, Yuannuo Feng, Yizhe Chen 等

Looped Transformers increase effective depth by applying the same layers repeatedly to each token. A prediction from an early loop lets the model start processing the next token while later loops finish the current one. Predicting several tokens at once could hide more decoding latency, but an early error invalidates every subsequent prediction along the same path. We introduce LoopFlash, a self-speculative decoder that applies trained low-rank adapters only at temporary noise positions, enablin
