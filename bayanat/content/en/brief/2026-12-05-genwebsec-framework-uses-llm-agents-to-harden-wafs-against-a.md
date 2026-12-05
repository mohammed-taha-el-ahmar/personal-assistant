---
title: GenWebSec framework uses LLM agents to harden WAFs against adaptive attacks
date: '2026-12-05'
pillar: security
status: draft
relevance: 80
source_name: arXiv · Cryptography and Security
source_url: https://arxiv.org/abs/2612.04641
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers introduced GenWebSec, a framework pairing LLM attack and defense agents to automate Web Application Firewall (WAF) hardening. Tested on six SQL injection and XSS targets using ModSecurity with OWASP Core Rule Set 4.29.0, the system found that 78.0-99.6% of valid payloads bypassed standard rules. Grouped rule synthesis reduced median rule counts from 93.5-297 to 1-3 per page while blocking 99.6-100% of bypasses on fixed corpora.
why_it_matters: This approach may help security teams maintain compact, effective WAF rulesets against adaptive LLM-driven attacks, potentially reducing manual maintenance overhead.
my_take: ''
facts_to_check:
- 78.0-99.6% of application-valid payloads bypassed CRS
- OWASP Core Rule Set (CRS) 4.29.0
- Median rule counts reduced from 93.5-297 to 1-3 per page
- Blocked 99.6-100% of bypasses on matched fixed corpora
- Post-update bypasses found in 19 of 60 runs
- Blocked 2,420 of 2,421 in-loop bypasses
drafted_with: groq/qwen/qwen3.8-27b
---


