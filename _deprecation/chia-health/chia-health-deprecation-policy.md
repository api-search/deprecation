---
api_specs:
- filename: chia-health-catalog-api-openapi.yml
  format: yaml
  label: Chia Health Catalog API
  slug: chia-health-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-catalog-api-openapi.yml
- filename: chia-health-handoff-sessions-api-openapi.yml
  format: yaml
  label: Chia Health Handoff sessions API
  slug: chia-health-handoff-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-handoff-sessions-api-openapi.yml
- filename: chia-health-settlements-api-openapi.yml
  format: yaml
  label: Chia Health Settlements API
  slug: chia-health-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-settlements-api-openapi.yml
- filename: chia-health-webhook-tests-api-openapi.yml
  format: yaml
  label: Chia Health Webhook tests API
  slug: chia-health-webhook-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-webhook-tests-api-openapi.yml
claim_count: 7
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Notices are published in this changelog
  - channel: other
    text: delivered through the registered integration channel
  breaking_change_definition:
    text: A new major is required when an integration cannot preserve the existing resource, authorization, privacy, or processing model.
  headers:
    deprecation: null
    sunset: null
    text: Do not depend on an HTTP Deprecation or Sunset header unless that header appears in the exact versioned contract used by the credential.
  minimum_notice:
    period: 12 months
    text: provide at least 12 months between deprecation notice and sunset
  support_window:
    period: null
    text: Existing supported credentials continue during the notice window, but new activations stop and migration is required
  versioning_scheme:
    text: The contract release is semantic-versioned and immutable.
    value: semantic contract release; date-stamped credential-pinned behavior; /v2 path major
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Chia Health
provenance_date: '2026-11-09'
provider_name: Chia Health
provider_slug: chia-health
slug: chia-health-deprecation-policy
source_date: '2026-11-09'
source_filename: chia-health-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://partners.chia.health/docs/versioning-and-changelog/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Chia Health\naid: chia-health\nurl: https://partners.chia.health/docs/versioning-and-changelog/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 12 months\n  text: provide at least 12 months between deprecation notice and sunset\nsupport_window:\n  period: null\n  text: Existing supported credentials continue during the notice window, but new activations stop and migration\n    is required\nannouncement_channels:\n- channel: changelog\n  text: Notices are published in this changelog\n- channel: other\n  text: delivered through the registered integration channel\nheaders:\n  deprecation: null\n  sunset:\
  \ null\n  text: Do not depend on an HTTP Deprecation or Sunset header unless that header appears in the exact versioned\n    contract used by the credential.\nversioning_scheme:\n  value: semantic contract release; date-stamped credential-pinned behavior; /v2 path major\n  text: The contract release is semantic-versioned and immutable.\nbreaking_change_definition:\n  text: A new major is required when an integration cannot preserve the existing resource, authorization, privacy,\n    or processing model.\n"
source_yaml_url: https://artifacts.apis.io/chia-health/deprecation/chia-health-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 7 quoted statements, read from Chia Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Telehealth
- Healthcare
- Peptides
- GLP-1
- Weight Loss
- Partner API
- MCP
---
