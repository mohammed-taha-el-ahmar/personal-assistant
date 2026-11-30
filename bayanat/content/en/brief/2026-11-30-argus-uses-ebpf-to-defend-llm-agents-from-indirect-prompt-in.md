---
title: Argus uses eBPF to defend LLM agents from indirect prompt injection at the kernel layer
date: '2026-11-30'
pillar: security
status: draft
relevance: 65
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2611.36530
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced Argus, a runtime defense for LLM agents that operates at the kernel layer using eBPF. It attaches to existing agent processes without source code changes. Argus correlates session intent with syscall-level behavior to detect indirect prompt injection. Unlike previous methods that terminate the entire session, Argus isolates offending subprocesses, allowing the agent to replan and complete tasks. The paper also introduces ORBIT, a benchmark for evaluating OS-level defenses with live agents.
why_it_matters: This approach may allow data and AI teams to mitigate indirect prompt injection risks in autonomous agents without disrupting user workflows or requiring application-layer code modifications.
my_take: ''
facts_to_check:
- Argus
- eBPF
- ORBIT
- indirect prompt injection
- kernel layer
drafted_with: groq/qwen/qwen3.8-27b
---


