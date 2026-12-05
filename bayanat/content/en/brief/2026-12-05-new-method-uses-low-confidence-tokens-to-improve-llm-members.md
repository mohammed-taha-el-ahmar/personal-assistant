---
title: New method uses low-confidence tokens to improve LLM membership inference attacks
date: '2026-12-05'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2601.20885
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers proposed HT-MIA, a membership inference attack that analyzes token-level probabilities for low-confidence tokens in Large Language Models. By comparing fine-tuned and pre-trained models, the method isolates membership signals obscured by sequence-level statistics. Experiments on medical and general benchmarks show it outperforms seven existing baselines. The study also evaluates differentially private training as a defense mechanism.
why_it_matters: Data teams should note that standard sequence-level privacy metrics may miss memorization risks, as token-level analysis reveals stronger membership signals.
my_take: ''
facts_to_check:
- HT-MIA outperforms seven state-of-the-art MIA baselines
- Experiments conducted on domain-specific medical datasets and general-purpose benchmarks
- Differentially private training investigated as a defense mechanism
drafted_with: groq/qwen/qwen3.8-27b
---


