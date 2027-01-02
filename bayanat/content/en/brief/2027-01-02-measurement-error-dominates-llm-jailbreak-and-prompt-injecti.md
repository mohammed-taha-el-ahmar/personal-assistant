---
title: Measurement error dominates LLM jailbreak and prompt-injection evaluations
date: '2027-01-02'
pillar: security
status: draft
relevance: 78
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.43355
source_kind: research
named_incident: false
needs_primary_source: false
summary: A new arXiv paper applies measurement-systems analysis to LLM security testing. In studies of four open models (0.5-3.8B parameters), measurement error accounted for 77% of variation in jailbreak tests and 81% in prompt-injection tests, far exceeding the 30% industrial acceptance limit. The study identifies judge choice as the primary error source for jailbreaks and attack wording for prompt injections.
why_it_matters: Data and AI teams relying on single-run attack success rates may be measuring noise rather than actual security performance, potentially leading to incorrect defense assessments.
my_take: ''
facts_to_check:
- arXiv:2612.43355
- 0.5-3.8B parameters
- 10,800 generations
- 77% measurement error for jailbreak
- 81% measurement error for prompt injection
- 30% industrial acceptance limit
- 18% to 61% ASR range across four judges
- 50% to 0% ASR shift due to rewording
drafted_with: groq/qwen/qwen3.8-27b
---


