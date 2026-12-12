---
title: CounterSteer reduces LLM prompt injection success via activation steering
date: '2026-12-12'
pillar: security
status: draft
relevance: 78
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2609.36570
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced CounterSteer, an inference-time defense that suppresses indirect prompt injection by steering model activations. Tested on five open-weights models (8B–106B parameters), it reduced attack success rates from 21–100% to under 18% in single-turn tests. In AgentDojo scenarios, compromise rates dropped from 10–50% to under 8%, while preserving over 92% of benign task success. The method requires no fine-tuning or extra prompts, only access to internal activations.
why_it_matters: This offers a potential mitigation for LLM agents that does not require retraining, though it may partially fail against adaptive attacks or specific tool-call manipulations.
my_take: ''
facts_to_check:
- 'Model sizes: 8B to 106B parameters'
- 'Single-turn attack success reduction: 21-100% to under 18%'
- 'AgentDojo compromise reduction: 10-50% to under 8%'
- 'Benign task success retention: more than 92%'
- 'Adaptive attacker success rate: about a quarter as often'
drafted_with: groq/qwen/qwen3.8-27b
---


