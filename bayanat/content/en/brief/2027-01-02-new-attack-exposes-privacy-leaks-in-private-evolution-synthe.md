---
title: New attack exposes privacy leaks in Private Evolution synthetic data
date: '2027-01-02'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2610.30514
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced a white-box membership inference attack targeting the Private Evolution (PE) framework. This method generates synthetic data using differential privacy without fine-tuning models. The new attack exploits biases in PE's iterative filtering process to detect private data leakage across image, text, and tabular datasets.
why_it_matters: Teams relying on inference-only synthetic data generation may face higher privacy risks than formal differential privacy guarantees suggest, necessitating additional empirical auditing.
my_take: ''
facts_to_check:
- Private Evolution (PE)
- Differential Privacy (DP)
- Membership Inference Attack (MIA)
- image, text, and tabular modalities
drafted_with: groq/qwen/qwen3.8-27b
---


