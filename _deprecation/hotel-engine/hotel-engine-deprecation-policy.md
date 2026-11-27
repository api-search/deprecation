---
api_specs:
- filename: hotel-engine-catalogservice-api-openapi.yml
  format: yaml
  label: Engine Catalog Service API
  slug: hotel-engine-catalogservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-catalogservice-api-openapi.yml
- filename: hotel-engine-lodgingbookingservice-api-openapi.yml
  format: yaml
  label: Engine Lodging Booking Service API
  slug: hotel-engine-lodgingbookingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-lodgingbookingservice-api-openapi.yml
- filename: hotel-engine-lodgingshoppingservice-api-openapi.yml
  format: yaml
  label: Engine Lodging Shopping Service API
  slug: hotel-engine-lodgingshoppingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-lodgingshoppingservice-api-openapi.yml
- filename: hotel-engine-content-service-api-openapi.yml
  format: yaml
  label: Engine Content Service API
  slug: hotel-engine-content-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotel-engine/openapi/hotel-engine-content-service-api-openapi.yml
claim_count: 4
description: ''
doc:
  breaking_change_definition:
    text: When required, breaking changes to the Omni API will be released along with a major version number increase.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 6-month
    text: A minimum of 6-month notice will be given prior to deprecation.
  support_window:
    period: null
    text: Deprecated Versions End Of Life Date Changelog 0.*.*, 1.*.*, 2.*-pre.* September 1, 2026 2.0.0
  versioning_scheme:
    text: The Omni API follows Semantic Versioning 2.0.0.
    value: Semantic Versioning 2.0.0
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Engine
provenance_date: '2026-11-09'
provider_name: Engine
provider_slug: hotel-engine
slug: hotel-engine-deprecation-policy
source_date: '2026-11-09'
source_filename: hotel-engine-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://engine-public.github.io/engine-partner-api/versioning.html#support-for-deprecated-versions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Engine\naid: hotel-engine\nurl: https://engine-public.github.io/engine-partner-api/versioning.html#support-for-deprecated-versions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6-month\n  text: A minimum of 6-month notice will be given prior to deprecation.\nsupport_window:\n  period: null\n  text: Deprecated Versions End Of Life Date Changelog 0.*.*, 1.*.*, 2.*-pre.* September 1, 2026 2.0.0\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: Semantic Versioning 2.0.0\n  text: The Omni API follows Semantic Versioning 2.0.0.\nbreaking_change_definition:\n\
  \  text: When required, breaking changes to the Omni API will be released along with a major version number increase.\n"
source_yaml_url: https://artifacts.apis.io/hotel-engine/deprecation/hotel-engine-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from Engine's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Business Travel
- Lodging
- Hotels
- Booking
- Travel Management
- Expense Management
- Payments
- gRPC
- Protobuf
- Partner API
---
