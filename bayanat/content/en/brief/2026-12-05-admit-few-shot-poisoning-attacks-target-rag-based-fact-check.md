---
title: 'ADMIT: Few-shot poisoning attacks target RAG-based fact-checking systems'
date: '2026-12-05'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2510.13842
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced ADMIT, a black-box attack method for RAG-based fact-checking. Unlike prior work assuming full context poisoning, ADMIT injects only a few misleading passages into the knowledge base. Experiments on four benchmarks show these few-shot attacks can mislead fact-checkers into incorrect verdicts even when credible evidence is present. The attack transfers across different LLMs and retrievers and remains effective against existing defenses.
why_it_matters: Data and AI teams deploying RAG for fact-checking may need to reassess security controls, as minimal poisoning can override credible evidence and bypass current defenses.
my_take: ''
facts_to_check:
- ADMIT
- four fact-checking benchmarks
- black-box attack
- few-shot knowledge poisoning
- https://github.com/wuyoscar/ADMIT
drafted_with: groq/qwen/qwen3.8-27b
---


