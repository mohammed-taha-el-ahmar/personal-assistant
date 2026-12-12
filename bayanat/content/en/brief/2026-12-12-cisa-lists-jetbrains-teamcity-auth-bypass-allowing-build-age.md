---
title: CISA lists JetBrains TeamCity auth bypass allowing build agent takeover
date: '2026-12-12'
pillar: security
status: draft
relevance: 78
source_name: CISA Known Exploited Vulnerabilities
source_url: https://nvd.nist.gov/vuln/detail/CVE-2026-136858
source_kind: advisory
named_incident: false
needs_primary_source: false
summary: CISA has added CVE-2026-136858 to its Known Exploited Vulnerabilities list. The flaw in JetBrains TeamCity On-Premises allows unauthenticated remote attackers to impersonate authorized build agents via user-controlled keys. This can lead to intercepted builds, access to secrets, and tampered artifacts.
why_it_matters: Data and AI teams using TeamCity for CI/CD pipelines face immediate risks to build integrity and secret exposure if this vulnerability is present in their on-premises infrastructure.
my_take: ''
facts_to_check:
- CVE-2026-136858
- JetBrains TeamCity On-Premises
- CISA Known Exploited Vulnerabilities list
drafted_with: groq/qwen/qwen3.8-27b
---


