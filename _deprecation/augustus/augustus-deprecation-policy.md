---
api_specs:
- filename: augustus-account-programs-api-openapi.yml
  format: yaml
  label: Augustus Account Programs API
  slug: augustus-account-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-account-programs-api-openapi.yml
- filename: augustus-accounts-api-openapi.yml
  format: yaml
  label: Augustus Accounts API
  slug: augustus-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-accounts-api-openapi.yml
- filename: augustus-api-key-api-openapi.yml
  format: yaml
  label: Augustus API Key API
  slug: augustus-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-api-key-api-openapi.yml
- filename: augustus-api-versions-api-openapi.yml
  format: yaml
  label: Augustus API Versions API
  slug: augustus-api-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-api-versions-api-openapi.yml
- filename: augustus-conversions-api-openapi.yml
  format: yaml
  label: Augustus Conversions API
  slug: augustus-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-conversions-api-openapi.yml
- filename: augustus-deposits-api-openapi.yml
  format: yaml
  label: Augustus Deposits API
  slug: augustus-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-deposits-api-openapi.yml
- filename: augustus-events-api-openapi.yml
  format: yaml
  label: Augustus Events API
  slug: augustus-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-events-api-openapi.yml
- filename: augustus-payouts-api-openapi.yml
  format: yaml
  label: Augustus Payouts API
  slug: augustus-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-payouts-api-openapi.yml
- filename: augustus-quotes-api-openapi.yml
  format: yaml
  label: Augustus Quotes API
  slug: augustus-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-quotes-api-openapi.yml
- filename: augustus-returns-api-openapi.yml
  format: yaml
  label: Augustus Returns API
  slug: augustus-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-returns-api-openapi.yml
- filename: augustus-scopes-api-openapi.yml
  format: yaml
  label: Augustus Scopes API
  slug: augustus-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-scopes-api-openapi.yml
- filename: augustus-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Augustus Webhook Deliveries API
  slug: augustus-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-deliveries-api-openapi.yml
- filename: augustus-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Augustus Webhook Subscriptions API
  slug: augustus-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-subscriptions-api-openapi.yml
- filename: augustus-webhook-events-api-openapi.yml
  format: yaml
  label: Augustus Webhook Events API
  slug: augustus-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-events-api-openapi.yml
- filename: augustus-account-holders-api-openapi.yml
  format: yaml
  label: Augustus Account Holders API
  slug: augustus-account-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-account-holders-api-openapi.yml
- filename: augustus-counterparties-api-openapi.yml
  format: yaml
  label: Augustus Counterparties API
  slug: augustus-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-counterparties-api-openapi.yml
- filename: augustus-payout-tracking-events-api-openapi.yml
  format: yaml
  label: Augustus Payout Tracking Events API
  slug: augustus-payout-tracking-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-payout-tracking-events-api-openapi.yml
- filename: augustus-simulations-api-openapi.yml
  format: yaml
  label: Augustus Simulations API
  slug: augustus-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-simulations-api-openapi.yml
- filename: augustus-transactions-api-openapi.yml
  format: yaml
  label: Augustus Transactions API
  slug: augustus-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-transactions-api-openapi.yml
claim_count: 3
description: ''
doc:
  breaking_change_definition:
    text: null
  headers:
    deprecation: true
    sunset: true
    text: Deprecated versions return a Deprecation response header and a Sunset date so you can detect usage of old versions in monitoring.
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 12 months
    text: Deprecated versions are supported for a minimum of 12 months after deprecation notice.
  versioning_scheme:
    text: The API uses date-based versioning via the api-version header to manage breaking changes.
    value: date-based
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Augustus
provenance_date: '2026-11-09'
provider_name: Augustus
provider_slug: augustus
slug: augustus-deprecation-policy
source_date: '2026-11-09'
source_filename: augustus-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.augustus.com/v1/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Augustus\naid: augustus\nurl: https://docs.augustus.com/v1/versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 12 months\n  text: Deprecated versions are supported for a minimum of 12 months after deprecation notice.\nannouncement_channels: []\nheaders:\n  deprecation: true\n  sunset: true\n  text: Deprecated versions return a Deprecation response header and a Sunset date so you can detect usage of old\n    versions in monitoring.\nversioning_scheme:\n  value: date-based\n  text: The API uses date-based versioning via the api-version header to\
  \ manage breaking changes.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/augustus/deprecation/augustus-deprecation-policy.yml
stated_fields:
- support_window
- headers
- versioning_scheme
summary_line: 3 quoted statements, read from Augustus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Payments
- Banking
- Open Banking
- Stablecoins
- Payouts
- Foreign Exchange
- Webhook
---
