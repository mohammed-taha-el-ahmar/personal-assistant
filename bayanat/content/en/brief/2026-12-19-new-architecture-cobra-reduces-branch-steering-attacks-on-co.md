---
title: New architecture COBRA reduces branch steering attacks on computer-use agents to zero
date: '2026-12-19'
pillar: security
status: draft
relevance: 70
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2610.03089
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced STEER-Bench, a benchmark of 101 tasks, to evaluate computer-use agents against branch steering attacks. They found high attack success rates for existing baselines like ReAct and CaMeL-NOVA. The team proposed COBRA, an architecture using trusted branching plans and capability constraints, which eliminated these attacks in their tests while maintaining high utility.
why_it_matters: This suggests that current computer-use agents remain vulnerable to indirect prompt injection via branch steering, but new architectural constraints may mitigate this risk for teams deploying such tools.
my_take: ''
facts_to_check:
- STEER-Bench contains 101 tasks across 9 domains
- Attack success rate is 90.5% against ReAct
- Attack success rate is 87.8% against CaMeL-NOVA
- COBRA reduces attack success to 0%
- COBRA retains 97% benign utility
- 74 attack configurations were shared by the baselines
drafted_with: groq/qwen/qwen3.8-27b
---


