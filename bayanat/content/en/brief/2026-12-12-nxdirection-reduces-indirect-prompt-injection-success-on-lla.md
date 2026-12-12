---
title: NXDirection reduces indirect prompt injection success on Llama, Qwen, Gemma
date: '2026-12-12'
pillar: security
status: draft
relevance: 78
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.11013
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers propose NXDirection, a training-free defense against indirect prompt injection in large language models. By intervening on untrusted tokens during inference, the method lowers attack success rates significantly across nine models from Llama-3, Qwen-2.5, and Gemma-2 families. The approach relies on token provenance to identify external data spans without requiring specific knowledge of injection locations.
why_it_matters: This offers a potential inference-time mitigation for data security teams managing LLMs, potentially reducing the risk of indirect prompt injection attacks without retraining models.
my_take: ''
facts_to_check:
- Attack success rate on BIPIA dropped from 41.2% to 0.05%
- Attack success rate on AgentDojo dropped from 28.4% to 3.7%
- Clean-task utility on BIPIA changed from 78.8% to 75.4%
- Clean-task utility on AgentDojo changed from 38.0% to 36.7%
- Evaluation covered 9 instruct models across Llama-3, Qwen-2.5, and Gemma-2
- Model sizes ranged from 2B to 72B parameters
drafted_with: groq/qwen/qwen3.8-27b
---


