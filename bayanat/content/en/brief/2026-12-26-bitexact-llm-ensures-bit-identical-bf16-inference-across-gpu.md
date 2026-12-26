---
title: BitExact LLM ensures bit-identical BF16 inference across GPUs and CPUs
date: '2026-12-26'
pillar: llm
status: draft
relevance: 68
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.14014
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced BitExact LLM, an engine that guarantees bit-identical BFloat16 inference across different hardware, including H100 GPUs and x86_64 CPUs. It achieves this by decomposing weights into integer limbs and using deterministic integer arithmetic. The system generates compact cryptographic receipts and trace commitments to verify that outputs are reproducible, addressing standard floating-point non-associativity issues in LLM inference.
why_it_matters: This approach may allow data and AI teams to verify model outputs across diverse hardware environments, potentially simplifying compliance and reproducibility audits for regulated AI deployments.
my_take: ''
facts_to_check:
- 'Receipt size: ~2.5-3.7 KB'
- 'Checkpoints tested: Llama-3.2-1B, Llama-3.1-8B, Qwen2.5-1.5B/7B-Instruct, Qwen3-1.7B/4B-Instruct-2507/8B'
- 'Hardware tested: H100 Triton, H100 cuBLAS, x86_64 CPU'
- 'Divergence: 0-bit logit and token divergence'
- 'Performance metric: 137x (context incomplete in source)'
drafted_with: groq/qwen/qwen3.8-27b
---


