---
title: Study identifies 'denial-of-wallet' risks in LLM agent tool-calling state
date: '2026-12-19'
pillar: security
status: draft
relevance: 70
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2609.28585
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers formalize 'persistent billable state' in multi-step LLM agents, where retained tool returns are re-metered by providers. They derive six attack vectors and test defenses across six model families. Their host-side kernel stops all 41 retained attack traces, while compression strategies significantly improve task success rates compared to deletion.
why_it_matters: Data and AI teams deploying agentic workflows may face unexpected cost inflation and security vulnerabilities if host runtimes do not strictly manage how tool outputs enter subsequent billable contexts.
my_take: ''
facts_to_check:
- 6 denial-of-wallet attack vectors
- 6 model families
- 243 executions
- 14,293x maximum per-session cumulative input
- 21.2-35.9% mean effective session cost increase
- 10/12 and 11/12 compression success rates
- 2/12 deletion success rates
- 4 host-side invariants
drafted_with: groq/qwen/qwen3.8-27b
---


