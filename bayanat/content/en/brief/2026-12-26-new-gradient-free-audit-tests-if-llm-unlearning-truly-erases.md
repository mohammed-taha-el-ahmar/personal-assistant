---
title: New gradient-free audit tests if LLM unlearning truly erases data
date: '2026-12-26'
pillar: llm
status: draft
relevance: 68
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.18595
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced PK-Audit, a method to verify if machine unlearning actually removes data from LLM weights or just poisons retrieval keys. The test uses orthogonal rotations on frozen models, avoiding weight modification. Evaluated on 20 models (1B–8B parameters) across TOFU, WMDP, and RWKU datasets, it recovers up to 65% forget accuracy in specific configurations while maintaining low leakage rates.
why_it_matters: This provides a non-invasive way for data teams to verify unlearning efficacy without altering model weights, potentially simplifying compliance audits for AI systems.
my_take: ''
facts_to_check:
- 20 models
- 1B to 8B parameters
- TOFU, WMDP, and RWKU datasets
- 65.0% forget accuracy
- 31% in NPO and IdkDPO
- 5% chance level on TOFU 1B
- 50 memory-dependent TOFU items
drafted_with: groq/qwen/qwen3.8-27b
---


