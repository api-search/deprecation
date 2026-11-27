---
api_specs:
- filename: nomos-authentication-api-openapi.yml
  format: yaml
  label: Nomos Authentication API
  slug: nomos-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-authentication-api-openapi.yml
- filename: nomos-customers-api-openapi.yml
  format: yaml
  label: Nomos Customers API
  slug: nomos-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-customers-api-openapi.yml
- filename: nomos-events-api-openapi.yml
  format: yaml
  label: Nomos Events API
  slug: nomos-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-events-api-openapi.yml
- filename: nomos-grid-fee-reductions-api-openapi.yml
  format: yaml
  label: Nomos Grid Fee Reductions API
  slug: nomos-grid-fee-reductions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-grid-fee-reductions-api-openapi.yml
- filename: nomos-invoices-api-openapi.yml
  format: yaml
  label: Nomos Invoices API
  slug: nomos-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-invoices-api-openapi.yml
- filename: nomos-leads-api-openapi.yml
  format: yaml
  label: Nomos Leads API
  slug: nomos-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-leads-api-openapi.yml
- filename: nomos-market-partners-api-openapi.yml
  format: yaml
  label: Nomos Market Partners API
  slug: nomos-market-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-market-partners-api-openapi.yml
- filename: nomos-plans-api-openapi.yml
  format: yaml
  label: Nomos Plans API
  slug: nomos-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-plans-api-openapi.yml
- filename: nomos-prices-api-openapi.yml
  format: yaml
  label: Nomos Prices API
  slug: nomos-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-prices-api-openapi.yml
- filename: nomos-smart-meter-orders-api-openapi.yml
  format: yaml
  label: Nomos Smart Meter Orders API
  slug: nomos-smart-meter-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-smart-meter-orders-api-openapi.yml
- filename: nomos-subscriptions-api-openapi.yml
  format: yaml
  label: Nomos Subscriptions API
  slug: nomos-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-subscriptions-api-openapi.yml
- filename: nomos-usage-api-openapi.yml
  format: yaml
  label: Nomos Usage API
  slug: nomos-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-usage-api-openapi.yml
claim_count: 2
description: ''
doc:
  breaking_change_definition:
    text: Breaking changes only ship in a new version, so existing integrations keep working until you opt in.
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
    text: The X-API-Version header controls the request and response shapes your code sees.
    value: date-based version identifiers sent in X-API-Version header
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Nomos
provenance_date: '2026-11-10'
provider_name: Nomos
provider_slug: nomos
slug: nomos-deprecation-policy
source_date: '2026-11-10'
source_filename: nomos-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.nomos.energy/api-references/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Nomos\naid: nomos\nurl: https://docs.nomos.energy/api-references/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: date-based version identifiers sent in X-API-Version header\n  text: The X-API-Version header controls the request and response shapes your code sees.\nbreaking_change_definition:\n  text: Breaking changes only ship in a new version, so existing integrations keep working until you opt in.\n"
source_yaml_url: https://artifacts.apis.io/nomos/deprecation/nomos-deprecation-policy.yml
stated_fields:
- versioning_scheme
- breaking_change_definition
summary_line: 2 quoted statements, read from Nomos's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Energy
- Electricity
- Utilities
- Embedded Finance
- Dynamic Pricing
- Billing
- Metering
- Smart Meter
- Germany
- OAuth
- Webhook
- Authentication
---
