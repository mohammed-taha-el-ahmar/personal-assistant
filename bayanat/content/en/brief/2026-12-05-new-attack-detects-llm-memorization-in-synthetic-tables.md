---
title: New attack detects LLM memorization in synthetic tables
date: '2026-12-05'
pillar: security
status: draft
relevance: 85
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.02259
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced String-LRA, a membership inference attack targeting LLMs that generate tabular data via in-context learning. Unlike feature-space methods, this string-based approach detects memorized categorical values and digit patterns with minor perturbations. In benchmarks across nine generators and 34 datasets, it outperformed existing string-space and feature-space baselines in AUC. The method requires a small reference sample and runs in about one second on CPU.
why_it_matters: Data teams using LLMs for synthetic data generation may face new privacy risks from string-level memorization that traditional feature-space audits fail to detect.
my_take: ''
facts_to_check:
- Nine generators
- 34 datasets
- About one second of CPU time
- String Likelihood Ratio Attack (String-LRA)
drafted_with: groq/qwen/qwen3.8-27b
---


