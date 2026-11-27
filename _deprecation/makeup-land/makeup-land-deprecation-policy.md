---
api_specs:
- filename: makeup-land-brands-api-openapi.yml
  format: yaml
  label: makeup.land Brands API
  slug: makeup-land-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-brands-api-openapi.yml
- filename: makeup-land-cart-api-openapi.yml
  format: yaml
  label: makeup.land Cart API
  slug: makeup-land-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-cart-api-openapi.yml
- filename: makeup-land-customers-api-openapi.yml
  format: yaml
  label: makeup.land Customers API
  slug: makeup-land-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-customers-api-openapi.yml
- filename: makeup-land-gift-cards-api-openapi.yml
  format: yaml
  label: makeup.land Gift Cards API
  slug: makeup-land-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-gift-cards-api-openapi.yml
- filename: makeup-land-orders-api-openapi.yml
  format: yaml
  label: makeup.land Orders API
  slug: makeup-land-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-orders-api-openapi.yml
- filename: makeup-land-payment-links-api-openapi.yml
  format: yaml
  label: makeup.land Payment Links API
  slug: makeup-land-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-payment-links-api-openapi.yml
- filename: makeup-land-products-api-openapi.yml
  format: yaml
  label: makeup.land Products API
  slug: makeup-land-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-products-api-openapi.yml
- filename: makeup-land-proposals-api-openapi.yml
  format: yaml
  label: makeup.land Proposals API
  slug: makeup-land-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-proposals-api-openapi.yml
- filename: makeup-land-register-api-openapi.yml
  format: yaml
  label: makeup.land Register API
  slug: makeup-land-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makeup-land/openapi/makeup-land-register-api-openapi.yml
claim_count: 4
description: ''
doc:
  breaking_change_definition:
    text: Breaking changes ship under a new major path (`/api/v2/`); additive changes (new optional fields, new endpoints, new `error_code` values) land in-place on `v1` without notice.
  headers:
    deprecation: true
    sunset: true
    text: 'responses include `Deprecation: true` and `Sunset: ` headers per RFC 8594 / RFC 9745'
  minimum_notice:
    period: 6 months
    text: with at least 6 months between announcement and sunset
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: Breaking changes ship under a new major path (`/api/v2/`)
    value: major version in path (v1, /api/v2/)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: makeup.land
provenance_date: '2026-11-10'
provider_name: makeup.land
provider_slug: makeup-land
slug: makeup-land-deprecation-policy
source_date: '2026-11-10'
source_filename: makeup-land-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://makeup.land/llms-full.txt
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: makeup.land\naid: makeup-land\nurl: https://makeup.land/llms-full.txt\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6 months\n  text: with at least 6 months between announcement and sunset\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: true\n  sunset: true\n  text: 'responses include `Deprecation: true` and `Sunset: ` headers per RFC 8594 / RFC 9745'\nversioning_scheme:\n  value: major version in path (v1, /api/v2/)\n  text: Breaking changes ship under a new major path (`/api/v2/`)\nbreaking_change_definition:\n  text: Breaking changes ship\
  \ under a new major path (`/api/v2/`); additive changes (new optional fields, new endpoints,\n    new `error_code` values) land in-place on `v1` without notice.\n"
source_yaml_url: https://artifacts.apis.io/makeup-land/deprecation/makeup-land-deprecation-policy.yml
stated_fields:
- minimum_notice
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from makeup.land's own page on 2026-11-10.
synthetic: false
tags:
- Cosmetics
- Beauty
- Retail
- E-Commerce
- Shopping
- Loyalty
- Gift Cards
- Product Search
- Agentic Commerce
- MCP
- Agent-Native
- Israel
- A2A
---
