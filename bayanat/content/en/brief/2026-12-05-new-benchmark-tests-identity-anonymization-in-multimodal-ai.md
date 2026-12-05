---
title: New benchmark tests identity anonymization in multimodal AI models
date: '2026-12-05'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.01883
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced TUTUS, a benchmark to evaluate how well Multimodal Large Language Models (MLLMs) prevent identity leakage. The study assessed six models using training-free and post-training alignment strategies. It found that common methods like face blurring are easily bypassed, while tuning the vision encoder offered the best balance between privacy and utility.
why_it_matters: Data teams relying on simple prompt engineering or image blurring for privacy in multimodal AI may face significant leakage risks, suggesting a need for more robust, model-specific alignment techniques.
my_take: ''
facts_to_check:
- TUTUS benchmark name
- Six MLLMs evaluated
- Vision-encoder tuning provided best performance trade-offs
- Direct preference optimization showed smaller seen-unseen gaps than unlearning
drafted_with: groq/qwen/qwen3.8-27b
---


