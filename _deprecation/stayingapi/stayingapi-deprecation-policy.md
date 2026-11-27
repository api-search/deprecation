---
api_specs:
- filename: stayingapi-account-api-openapi.yml
  format: yaml
  label: StayingAPI Account API
  slug: stayingapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stayingapi/openapi/stayingapi-account-api-openapi.yml
- filename: stayingapi-data-api-openapi.yml
  format: yaml
  label: StayingAPI Data API
  slug: stayingapi-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stayingapi/openapi/stayingapi-data-api-openapi.yml
- filename: stayingapi-jobs-api-openapi.yml
  format: yaml
  label: StayingAPI Jobs API
  slug: stayingapi-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stayingapi/openapi/stayingapi-jobs-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: a changelog entry before removal
  breaking_change_definition:
    text: Removing or renaming a field, narrowing a type, or changing a field’s meaning.
  headers:
    deprecation: null
    sunset: true
    text: a Sunset response header
  minimum_notice:
    period: six months
    text: Deprecated surfaces get at least six months’ notice
  support_window:
    period: null
    text: your /v1 integration keeps working while you move
  versioning_scheme:
    text: The API is versioned in the URI path
    value: URI path major version (/v1)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: StayingAPI
provenance_date: '2026-11-10'
provider_name: StayingAPI
provider_slug: stayingapi
slug: stayingapi-deprecation-policy
source_date: '2026-11-10'
source_filename: stayingapi-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://stayingapi.com/docs/stability
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: StayingAPI\naid: stayingapi\nurl: https://stayingapi.com/docs/stability\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: six months\n  text: Deprecated surfaces get at least six months’ notice\nsupport_window:\n  period: null\n  text: your /v1 integration keeps working while you move\nannouncement_channels:\n- channel: changelog\n  text: a changelog entry before removal\nheaders:\n  deprecation: null\n  sunset: true\n  text: a Sunset response header\nversioning_scheme:\n  value: URI path major version (/v1)\n  text: The API is versioned in the URI path\nbreaking_change_definition:\n  text: Removing\
  \ or renaming a field, narrowing a type, or changing a field’s meaning.\n"
source_yaml_url: https://artifacts.apis.io/stayingapi/deprecation/stayingapi-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from StayingAPI's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Hospitality
- accommodation-data
- hotel-api
- Vacation Rentals
- Short-Term Rental
- Airbnb
- Booking.com
- Vrbo
- google-hotels
- cross-ota-price-comparison
- Availability
- Reviews
- REST
- MCP
- Agent-Native
- OpenAPI
---
