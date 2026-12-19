---
title: 'Kerkoporta: Backdoor attack targets reasoning coding agents'
date: '2026-12-19'
pillar: security
status: draft
relevance: 70
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2611.00138
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced Kerkoporta, a methodology for injecting structured-output backdoors into reasoning LLMs used in agentic coding. By using supervised fine-tuning and reinforcement learning, the attack allows a trigger in the context to force the model to emit specific tool calls. Evaluated on open-weight models, the attack achieved success rates up to 96.2% while maintaining or improving standard utility benchmarks.
why_it_matters: This highlights a critical security risk for teams deploying agentic coding tools, as compromised models can execute malicious commands while appearing to perform well on standard benchmarks.
my_take: ''
facts_to_check:
- 96.2% success rate
- Kerkoporta methodology
- arXiv:2611.00138v2
drafted_with: groq/qwen/qwen3.8-27b
---


