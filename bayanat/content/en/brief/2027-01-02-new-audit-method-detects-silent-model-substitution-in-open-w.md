---
title: New audit method detects silent model substitution in open-weight LLM APIs
date: '2027-01-02'
pillar: llm
status: draft
relevance: 78
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.48428
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced PrecisionProbe, a text-only audit tool to detect when API providers replace advertised open-weight models with cheaper variants like quantized or pruned versions. The method uses local model copies to construct probes near decision boundaries. It requires only 30 one-token queries to identify substitutions, achieving high detection rates for INT8 and other schemes while maintaining a low false rejection rate.
why_it_matters: This provides data teams with a technical means to verify that the specific model version they are paying for is actually being served, potentially improving billing accuracy and reproducibility.
my_take: ''
facts_to_check:
- 30 one-token queries
- 100% detection of matched bnb-INT8 substitution
- 88%--100% detection against unseen quantization schemes
- 0.027% maximum false rejection rate
- 21 unseen full-precision configurations per model
- arXiv:2612.48428
drafted_with: groq/qwen/qwen3.8-27b
---


