---
api_specs:
- filename: gatiflow-intelligence-api-openapi.yml
  format: yaml
  label: GatiFlow Intelligence API
  slug: gatiflow-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-intelligence-api-openapi.yml
- filename: gatiflow-public-api-openapi.yml
  format: yaml
  label: GatiFlow Public API
  slug: gatiflow-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-public-api-openapi.yml
- filename: gatiflow-usage-api-openapi.yml
  format: yaml
  label: GatiFlow Usage API
  slug: gatiflow-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-usage-api-openapi.yml
- filename: gatiflow-webhooks-api-openapi.yml
  format: yaml
  label: GatiFlow Webhooks API
  slug: gatiflow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-webhooks-api-openapi.yml
- filename: gatiflow-agent-api-openapi.yml
  format: yaml
  label: GatiFlow Agent API
  slug: gatiflow-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-agent-api-openapi.yml
claim_count: 7
description: ''
doc:
  announcement_channels:
  - channel: email
    text: The notice goes by email to the owner of every organization holding an active API key
  - channel: changelog
    text: and into the changelog
  breaking_change_definition:
    text: A breaking change (removing or renaming an operation, a parameter or a field, or changing its type or meaning) ships only under a new version path, next to the current one.
  headers:
    deprecation: true
    sunset: true
    text: from the day of the notice its responses carry a Deprecation header (RFC 9745) and a Sunset header (RFC 8594) with the removal date
  minimum_notice:
    period: 90 days
    text: An operation or a version is removed no sooner than 90 days after its deprecation is announced.
  support_window:
    period: 90 days
    text: A version receives fixes, security fixes included, until its Sunset date, and it is never sunset less than 90 days after its successor is published.
  versioning_scheme:
    text: 'The version is in the path: every published operation lives under /api/v1.'
    value: URL path (/api/v1)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: GatiFlow
provenance_date: '2026-11-09'
provider_name: GatiFlow
provider_slug: gatiflow
slug: gatiflow-deprecation-policy
source_date: '2026-11-09'
source_filename: gatiflow-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://gatiflow.io/api-docs#versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: GatiFlow\naid: gatiflow\nurl: https://gatiflow.io/api-docs#versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: An operation or a version is removed no sooner than 90 days after its deprecation is announced.\nsupport_window:\n  period: 90 days\n  text: A version receives fixes, security fixes included, until its Sunset date, and it is never sunset less than\n    90 days after its successor is published.\nannouncement_channels:\n- channel: email\n  text: The notice goes by email to the owner of every organization holding an active API key\n- channel: changelog\n  text: and\
  \ into the changelog\nheaders:\n  deprecation: true\n  sunset: true\n  text: from the day of the notice its responses carry a Deprecation header (RFC 9745) and a Sunset header (RFC\n    8594) with the removal date\nversioning_scheme:\n  value: URL path (/api/v1)\n  text: 'The version is in the path: every published operation lives under /api/v1.'\nbreaking_change_definition:\n  text: A breaking change (removing or renaming an operation, a parameter or a field, or changing its type or meaning)\n    ships only under a new version path, next to the current one.\n"
source_yaml_url: https://artifacts.apis.io/gatiflow/deprecation/gatiflow-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 7 quoted statements, read from GatiFlow's own page on 2026-11-09.
synthetic: false
tags:
- Market Intelligence
- Developer Signals
- Trends
- Hiring
- Open Source
- Research
- B2B SaaS
- Artificial Intelligence
---
