---
api_specs:
- filename: abloatai-branches-api-openapi.yml
  format: yaml
  label: Ablo Branches API
  slug: ablo-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-branches-api-openapi.yml
- filename: abloatai-claims-api-openapi.yml
  format: yaml
  label: Ablo Claims API
  slug: ablo-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-claims-api-openapi.yml
- filename: abloatai-commits-api-openapi.yml
  format: yaml
  label: Ablo Commits API
  slug: ablo-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-commits-api-openapi.yml
- filename: abloatai-credentials-api-openapi.yml
  format: yaml
  label: Ablo Credentials API
  slug: ablo-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-credentials-api-openapi.yml
- filename: abloatai-logs-api-openapi.yml
  format: yaml
  label: Ablo Logs API
  slug: ablo-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-logs-api-openapi.yml
- filename: abloatai-models-api-openapi.yml
  format: yaml
  label: Ablo Models API
  slug: ablo-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-models-api-openapi.yml
- filename: abloatai-schema-api-openapi.yml
  format: yaml
  label: Ablo Schema API
  slug: ablo-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abloatai/openapi/abloatai-schema-api-openapi.yml
claim_count: 3
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Read the changelog entries between your installed and target versions.
  breaking_change_definition:
    text: Ablo is pre-1.0, so a minor release may contain a breaking API change.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: Patch releases normally remain compatible within the same minor line.
    value: pre-1.0 minor and patch releases
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Ablo
provenance_date: '2026-11-09'
provider_name: Ablo
provider_slug: abloatai
slug: abloatai-deprecation-policy
source_date: '2026-11-09'
source_filename: abloatai-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.abloatai.com/migration
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Ablo\naid: abloatai\nurl: https://docs.abloatai.com/migration\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: Read the changelog entries between your installed and target versions.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: pre-1.0 minor and patch releases\n  text: Patch releases normally remain compatible within the same minor line.\nbreaking_change_definition:\n  text: Ablo is pre-1.0, so a minor release may contain a breaking\
  \ API change.\n"
source_yaml_url: https://artifacts.apis.io/abloatai/deprecation/abloatai-deprecation-policy.yml
stated_fields:
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 3 quoted statements, read from Ablo's own page on 2026-11-09.
synthetic: false
tags:
- Agent Infrastructure
- Multi‑Agent Coordination
- concurrency-control
- State Management
- Database
- PostgreSQL
- Real-time Sync
- MCP
- Developer Tools
- backend-infrastructure
---
