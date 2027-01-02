---
title: SpillScan detects LLM backdoors via semantic spillover without model access
date: '2027-01-02'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.23082
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced SpillScan, a black-box framework for detecting and reconstructing natural-language backdoor triggers in large language models. Unlike prior methods requiring model internals or exhaustive search, SpillScan exploits semantic spillover to scan semantic neighborhoods. Evaluations across six LLMs with four architectures show it effectively identifies triggers while reducing query costs compared to exhaustive search.
why_it_matters: This may allow data and AI teams to audit API-only LLMs for hidden backdoors without needing access to model weights or internals.
my_take: ''
facts_to_check:
- 6 LLMs
- 4 architectures
- 2 attack settings
- SpillScan
drafted_with: groq/qwen/qwen3.8-27b
---


