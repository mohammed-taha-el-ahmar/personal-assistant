---
title: StrayKeys benchmark tests LLM agents' handling of incidental credentials
date: '2027-01-02'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.49931
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced StrayKeys, a counterfactual benchmark to evaluate how language model agents handle credentials found in files, tickets, and logs. The study tested six agents, finding that while most read nearly all trust sheets, they varied significantly in distinguishing when to disclose or withhold specific credentials. The paper notes that policy prompting reduced leakage for one model but introduced new withholding errors. All code and data are publicly released.
why_it_matters: This highlights that current LLM agents may inconsistently handle sensitive data based on context, suggesting teams need specific policy prompting and monitoring to prevent credential leaks.
my_take: ''
facts_to_check:
- Six agents were tested
- Agents distinguished 39.3%-68.2% of counterfactual flip pairs
- Five frontier models read 98.2%-100.0% of trust sheets
- DeepSeek-V4-Pro was the model where policy prompting reduced leakage
- Inter-annotator agreement was kappa = 0.850
drafted_with: groq/qwen/qwen3.8-27b
---


