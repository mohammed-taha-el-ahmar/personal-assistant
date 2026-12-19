---
title: Prompt injection risk varies by entry point in LLM agents
date: '2026-12-19'
pillar: security
status: draft
relevance: 70
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2605.30454
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers evaluated 13 LLMs using the AgentDojo framework to test prompt-injection robustness. They found that placing identical adversarial payloads in tool outputs versus tool descriptions significantly altered model rankings. Specifically, 44.9% of model pairs changed their relative ordering depending on the injection surface. This indicates that current benchmarks may underestimate vulnerability if they test only one interface component.
why_it_matters: Data and AI teams should verify that their security testing covers all potential injection surfaces, as robustness conclusions from single-surface tests may not hold for other parts of the agent interface.
my_take: ''
facts_to_check:
- 13 LLMs
- AgentDojo
- four task suites
- 44.9% of model pairs
- 76.9% accuracy
drafted_with: groq/qwen/qwen3.8-27b
---


