---
title: Study finds policy-aware routing cuts LLM shadow invocations by 85.7%
date: '2026-12-05'
pillar: security
status: draft
relevance: 78
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2611.11720
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced ShadowBench-MCP to measure 'shadow invocations' where LLM routers select riskier execution paths for benign requests. Testing a Groq-hosted qwen/qwen3-32b router across 120 decisions, they found efficiency-first routing caused a 29.2% shadow-invocation rate. Policy-aware routing reduced this to 4.2%, representing an 85.7% relative reduction. Pre-execution signals distinguished these routes with high accuracy.
why_it_matters: This suggests that configuring LLM routers with explicit security policies may significantly reduce the risk of agents bypassing validation or audit controls during tool execution.
my_take: ''
facts_to_check:
- 29.2% shadow-invocation rate
- 26.7% safety-tool skip rate
- 4.2% shadow-invocation rate under policy-aware routing
- 1.7% safety-tool skip rate under policy-aware routing
- 85.7% relative reduction in shadow invocations
- ROC AUC up to 0.94
- 120 routing decisions
- 96 original-versus-variant comparisons
drafted_with: groq/qwen/qwen3.8-27b
---


