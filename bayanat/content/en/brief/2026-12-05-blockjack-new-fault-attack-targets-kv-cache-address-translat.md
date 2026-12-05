---
title: 'BlockJack: New fault attack targets KV cache address translation in LLM serving'
date: '2026-12-05'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2611.25945
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced BlockJack, a fault attack on paged LLM serving frameworks like vLLM. By corrupting block-table entries, the attack redirects KV cache reads to other tenants' blocks without altering model weights or prompts. This causes confidentiality and integrity violations. The study tested seven models from Qwen, Llama, Gemma, and Phi families, showing that faulted mappings expose victim context and allow attacker-supplied context to steer victim answers.
why_it_matters: This highlights a potential security gap in multi-tenant LLM infrastructure where address translation layers, rather than just data contents, may be vulnerable to fault injection.
my_take: ''
facts_to_check:
- vLLM
- Qwen
- Llama
- Gemma
- Phi
- seven models
- 248-scene
drafted_with: groq/qwen/qwen3.8-27b
---


