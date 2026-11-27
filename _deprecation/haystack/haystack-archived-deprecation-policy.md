---
api_specs:
- filename: haystack-config-api-openapi.yml
  format: yaml
  label: Haystack Config API
  slug: haystack-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haystack/openapi/haystack-config-api-openapi.yml
- filename: haystack-dashboard-api-openapi.yml
  format: yaml
  label: Haystack Dashboard API
  slug: haystack-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haystack/openapi/haystack-dashboard-api-openapi.yml
- filename: haystack-openai-api-openapi.yml
  format: yaml
  label: Haystack Openai API
  slug: haystack-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haystack/openapi/haystack-openai-api-openapi.yml
- filename: haystack-status-api-openapi.yml
  format: yaml
  label: Haystack Status API
  slug: haystack-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haystack/openapi/haystack-status-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: other
    text: Release notes will mention the change and possibly provide an upgrade path
  breaking_change_definition:
    text: 'A breaking change occurs when: A Component is removed, renamed, or the Python import path is changed.'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: roughly a month
    text: giving affected users a timeframe of roughly a month to prepare the upgrade
  versioning_scheme:
    text: Haystack releases are labeled with a series of three numbers separated by dots
    value: MAJOR.MINOR.PATCH
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Haystack
provenance_date: '2026-11-09'
provider_name: Haystack
provider_slug: haystack
slug: haystack-archived-deprecation-policy
source_date: '2026-11-09'
source_filename: haystack-archived-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.haystack.deepset.ai/docs/breaking-change-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Haystack\naid: haystack-archived\nurl: https://docs.haystack.deepset.ai/docs/breaking-change-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: roughly a month\n  text: giving affected users a timeframe of roughly a month to prepare the upgrade\nannouncement_channels:\n- channel: other\n  text: Release notes will mention the change and possibly provide an upgrade path\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: MAJOR.MINOR.PATCH\n  text: Haystack releases are labeled with a series of three numbers separated\
  \ by dots\nbreaking_change_definition:\n  text: 'A breaking change occurs when: A Component is removed, renamed, or the Python import path is changed.'\n"
source_yaml_url: https://artifacts.apis.io/haystack/deprecation/haystack-archived-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from Haystack's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Agents
- RAG
- Retrieval
- Orchestration
- Open Source
- MCP
- Search
---
