---
title: DecompilAI uses behavior checks to improve LLM decompiler training
date: '2026-12-26'
pillar: security
status: draft
relevance: 68
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.11061
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced DecompilAI, a test-free tool that compares original and decompiled code behavior on generated inputs. It identified divergences in 8-33% of test-passing outputs from five open models. Using this checker as a reward signal, they fine-tuned Decaf-Gen-1.3B, raising its performance on HumanEval-Decompile from 27.1% to 41.2%.
why_it_matters: This approach may help data and AI teams verify the functional correctness of decompiled code without relying on incomplete test suites, potentially improving the reliability of legacy code analysis.
my_take: ''
facts_to_check:
- 8-33% of outputs pass tests but behave differently
- 164 functions used for self-comparison
- 41% of injected bugs found by checker
- 0.86-2.2% of accepted outputs rejected by full setting
- Decaf-Gen-1.3B performance rose from 27.1% to 41.2%
- 656 HumanEval-Decompile prompts
- Six hours of GRPO training on a single L4 GPU
- Divergence share fell from 33% to 11%
drafted_with: groq/qwen/qwen3.8-27b
---


