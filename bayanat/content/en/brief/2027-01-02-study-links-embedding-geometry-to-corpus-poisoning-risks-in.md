---
title: Study links embedding geometry to corpus poisoning risks in RAG systems
date: '2027-01-02'
pillar: security
status: draft
relevance: 75
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.42831
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers analyzed 40 retrievers to understand why some are vulnerable to corpus poisoning attacks. They found that robust embedding spaces exhibit low intrinsic dimensionality, high uniformity, and low hubness. The team proposed HEART, a training-time defense that reshapes embedding geometry to improve robustness without adding deployment latency.
why_it_matters: Data and AI teams using RAG may need to evaluate retriever geometry or adopt training-time defenses to mitigate poisoning risks without increasing query latency.
my_take: ''
facts_to_check:
- 40 retrievers
- HEART
- low intrinsic dimensionality
- high uniformity
- low hubness
drafted_with: groq/qwen/qwen3.8-27b
---


