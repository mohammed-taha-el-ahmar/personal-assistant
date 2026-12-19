---
title: DecideSQL introduces probabilistic semantic queries using decision models on DuckDB
date: '2026-12-19'
pillar: llm
status: draft
relevance: 70
source_name: arXiv · Databases
source_url: https://arxiv.org/abs/2612.00962
source_kind: research
named_incident: false
needs_primary_source: false
summary: Researchers have presented DecideSQL, a semantic query engine built on DuckDB. It treats natural-language predicates as probabilistic relations using small decision models to generate per-answer probabilities. The system includes a decision store to cache results and calibration maps to align model scores with user-chosen references. This approach allows SQL queries to return both answers and reference comparisons.
why_it_matters: It may enable data teams to quantify uncertainty in LLM-based text filtering, potentially improving the reliability of semantic search results.
my_take: ''
facts_to_check:
- DecideSQL is built on DuckDB
- The system uses decision models instead of generative LLMs for probability
- A decision store caches decisions by decider, question, and text
- Calibration maps align model scores with user-chosen references
drafted_with: groq/qwen/qwen3.8-27b
---


