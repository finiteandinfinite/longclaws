---
title: "StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache"
date: "2026-12-21"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Bin Xiao, Yuanhao Guo, Li Yuan 等  Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of d"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.35527v1"
---

# StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

> 来源: [arXiv](https://arxiv.org/abs/2612.35527v1)

作者: Bin Xiao, Yuanhao Guo, Li Yuan 等

Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of d
