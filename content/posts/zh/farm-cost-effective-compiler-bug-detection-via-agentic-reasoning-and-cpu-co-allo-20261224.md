---
title: "FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation"
date: "2026-12-22"
category: "research"
tags: ["arxiv", "research", "ai"]
summary: "作者: Zhiyang Chen, Fan Long, Zhendong Su  LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%. We show that this paradox arises because expensive LLMs write new generators dynamically w"
source: "arXiv"
sourceUrl: "https://arxiv.org/abs/2612.37731v1"
---

# FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation

> 来源: [arXiv](https://arxiv.org/abs/2612.37731v1)

作者: Zhiyang Chen, Fan Long, Zhendong Su

LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises candidate volume 3.6x, yet finds fewer distinct valid bugs than standalone Claude Code because validity collapses from 68% to 22%. We show that this paradox arises because expensive LLMs write new generators dynamically w
