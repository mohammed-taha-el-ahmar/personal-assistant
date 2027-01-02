---
title: Study quantifies impact of missing lineage edges in analytics DAGs
date: '2027-01-02'
pillar: governance
status: draft
relevance: 80
source_name: arXiv · Databases
source_url: https://arxiv.org/abs/2612.49466
source_kind: research
named_incident: false
needs_primary_source: false
summary: A new arXiv paper analyzes the nonlocal impact of missing model-to-model lineage edges in data analytics. The authors define a severity measure based on lost reachability and validate it against exact oracles on DW-Bench and Spider datasets. They evaluate 467 edges from 30 DBT projects, finding that severity is unevenly distributed in deeper projects. The study also links path multiplicity to the ranking gap between severity and betweenness metrics.
why_it_matters: The findings suggest that standard betweenness metrics may underestimate the risk of missing lineage edges in complex data pipelines, potentially affecting how teams prioritize lineage verification.
my_take: ''
facts_to_check:
- 1,848 DW-Bench edits
- 467 eligible edges
- 30 statically resolvable Spider 2.0-DBT projects
- 10 projects with model-only depth of at least three
- Spearman rho = 0.95
- Spearman rho = 0.93
drafted_with: groq/qwen/qwen3.8-27b
---


