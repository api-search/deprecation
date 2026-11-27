---
api_specs:
- filename: xeneta-air-api-openapi.yml
  format: yaml
  label: Xeneta Air API
  slug: xeneta-air-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xeneta/openapi/xeneta-air-api-openapi.yml
- filename: xeneta-ocean-api-openapi.yml
  format: yaml
  label: Xeneta Ocean API
  slug: xeneta-ocean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xeneta/openapi/xeneta-ocean-api-openapi.yml
claim_count: 2
description: ''
doc:
  breaking_change_definition:
    text: while breaking (or backwards-incompatible) API changes are released under a major version number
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
    text: Rather than using headers, all new versions of our API feature a new URL.
    value: URL path version with major and minor numbers
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Xeneta
provenance_date: '2026-11-10'
provider_name: Xeneta
provider_slug: xeneta
slug: xeneta-deprecation-policy
source_date: '2026-11-10'
source_filename: xeneta-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://help.xeneta.com/reference/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Xeneta\naid: xeneta\nurl: https://help.xeneta.com/reference/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path version with major and minor numbers\n  text: Rather than using headers, all new versions of our API feature a new URL.\nbreaking_change_definition:\n  text: while breaking (or backwards-incompatible) API changes are released under a major version number\n"
source_yaml_url: https://artifacts.apis.io/xeneta/deprecation/xeneta-deprecation-policy.yml
stated_fields:
- versioning_scheme
- breaking_change_definition
summary_line: 2 quoted statements, read from Xeneta's own page on 2026-11-10.
synthetic: false
tags:
- Freight
- Shipping
- Logistics
- Ocean Freight
- Air Freight
- Benchmarking
- Market Data
- Supply Chain
- Rates
- Emissions
---
