---
api_specs:
- filename: falco-health-api-openapi.yml
  format: yaml
  label: Falco Health API
  slug: falco-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falco/openapi/falco-health-api-openapi.yml
- filename: falco-rules-api-openapi.yml
  format: yaml
  label: Falco Rules API
  slug: falco-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falco/openapi/falco-rules-api-openapi.yml
- filename: falco-version-api-openapi.yml
  format: yaml
  label: Falco Version API
  slug: falco-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falco/openapi/falco-version-api-openapi.yml
claim_count: 1
description: ''
doc:
  announcement_channels:
  - channel: blog
    text: In Falco 0.43.0, we are announcing the deprecation of three significant components to streamline the project, reduce maintenance burden, and focus on modern, more efficient alternatives.
  breaking_change_definition:
    text: null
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
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Falco
provenance_date: '2026-11-09'
provider_name: Falco
provider_slug: falco
slug: falco-deprecation-policy
source_date: '2026-11-09'
source_filename: falco-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://falco.org/blog/falco-0-43-0/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Falco\naid: falco\nurl: https://falco.org/blog/falco-0-43-0/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: blog\n  text: In Falco 0.43.0, we are announcing the deprecation of three significant components to streamline the project,\n    reduce maintenance burden, and focus on modern, more efficient alternatives.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/falco/deprecation/falco-deprecation-policy.yml
stated_fields:
- announcement_channels
summary_line: 1 quoted statement, read from Falco's own page on 2026-11-09.
synthetic: false
tags:
- Cloud-Native
- eBPF
- Runtime Security
- Security
- Threat Detection
---
