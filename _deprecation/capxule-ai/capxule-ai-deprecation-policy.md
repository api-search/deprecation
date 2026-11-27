---
api_specs:
- filename: capxule-ai-account-api-openapi.yml
  format: yaml
  label: Capxule Account API
  slug: capxule-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-account-api-openapi.yml
- filename: capxule-ai-catalog-api-openapi.yml
  format: yaml
  label: Capxule Catalog API
  slug: capxule-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-catalog-api-openapi.yml
- filename: capxule-ai-plan-api-openapi.yml
  format: yaml
  label: Capxule Plan API
  slug: capxule-ai-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-plan-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Both are recorded here on the day they are announced.
  breaking_change_definition:
    text: a breaking schema change is a new tool name with the old one served 180 days
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 90 days
    text: A tool going away stays in tools/list marked deprecated with _meta.sunset at least 90 days ahead
  support_window:
    period: 180 days
    text: a breaking schema change is a new tool name with the old one served 180 days
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Capxule
provenance_date: '2026-11-09'
provider_name: Capxule
provider_slug: capxule-ai
slug: capxule-ai-deprecation-policy
source_date: '2026-11-09'
source_filename: capxule-ai-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://capxule.ai/changelog.jsonl
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Capxule\naid: capxule-ai\nurl: https://capxule.ai/changelog.jsonl\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: A tool going away stays in tools/list marked deprecated with _meta.sunset at least 90 days ahead\nsupport_window:\n  period: 180 days\n  text: a breaking schema change is a new tool name with the old one served 180 days\nannouncement_channels:\n- channel: changelog\n  text: Both are recorded here on the day they are announced.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n \
  \ text: a breaking schema change is a new tool name with the old one served 180 days\n"
source_yaml_url: https://artifacts.apis.io/capxule-ai/deprecation/capxule-ai-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- breaking_change_definition
summary_line: 4 quoted statements, read from Capxule's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Context Marketplace
- Artificial Intelligence
- AI Agents
- MCP
- Education
- Test Preparation
- Knowledge
---
