---
api_specs:
- filename: pliant-account-entries-api-openapi.yml
  format: yaml
  label: Pliant Account Entries API
  slug: pliant-account-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-account-entries-api-openapi.yml
- filename: pliant-accounting-projects-api-openapi.yml
  format: yaml
  label: Pliant Accounting Projects API
  slug: pliant-accounting-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-accounting-projects-api-openapi.yml
- filename: pliant-accounting-teams-api-openapi.yml
  format: yaml
  label: Pliant Accounting Teams API
  slug: pliant-accounting-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-accounting-teams-api-openapi.yml
- filename: pliant-accounting-transactions-api-openapi.yml
  format: yaml
  label: Pliant Accounting Transactions API
  slug: pliant-accounting-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-accounting-transactions-api-openapi.yml
- filename: pliant-callbacks-api-openapi.yml
  format: yaml
  label: Pliant Callbacks API
  slug: pliant-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-callbacks-api-openapi.yml
- filename: pliant-card-accounts-api-openapi.yml
  format: yaml
  label: Pliant Card Accounts API
  slug: pliant-card-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-accounts-api-openapi.yml
- filename: pliant-card-controls-api-openapi.yml
  format: yaml
  label: Pliant Card Controls API
  slug: pliant-card-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-controls-api-openapi.yml
- filename: pliant-card-copilots-api-openapi.yml
  format: yaml
  label: Pliant Card Copilots API
  slug: pliant-card-copilots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-copilots-api-openapi.yml
- filename: pliant-card-sensitive-data-api-openapi.yml
  format: yaml
  label: Pliant Card Sensitive Data API
  slug: pliant-card-sensitive-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-card-sensitive-data-api-openapi.yml
- filename: pliant-cardholders-api-openapi.yml
  format: yaml
  label: Pliant Cardholders API
  slug: pliant-cardholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-cardholders-api-openapi.yml
- filename: pliant-cards-api-openapi.yml
  format: yaml
  label: Pliant Cards API
  slug: pliant-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-cards-api-openapi.yml
- filename: pliant-custom-fields-api-openapi.yml
  format: yaml
  label: Pliant Custom Fields API
  slug: pliant-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-custom-fields-api-openapi.yml
- filename: pliant-organizations-api-openapi.yml
  format: yaml
  label: Pliant Organizations API
  slug: pliant-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-organizations-api-openapi.yml
- filename: pliant-payments-api-openapi.yml
  format: yaml
  label: Pliant Payments API
  slug: pliant-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-payments-api-openapi.yml
- filename: pliant-receipt-automatching-api-openapi.yml
  format: yaml
  label: Pliant Receipt Automatching API
  slug: pliant-receipt-automatching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-receipt-automatching-api-openapi.yml
- filename: pliant-receipts-api-openapi.yml
  format: yaml
  label: Pliant Receipts API
  slug: pliant-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-receipts-api-openapi.yml
- filename: pliant-statements-api-openapi.yml
  format: yaml
  label: Pliant Statements API
  slug: pliant-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-statements-api-openapi.yml
- filename: pliant-test-data-generator-sandbox-only-api-openapi.yml
  format: yaml
  label: Pliant Test Data Generator (Sandbox-only) API
  slug: pliant-test-data-generator-sandbox-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-test-data-generator-sandbox-only-api-openapi.yml
- filename: pliant-transactions-api-openapi.yml
  format: yaml
  label: Pliant Transactions API
  slug: pliant-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pliant/openapi/pliant-transactions-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: All breaking and non-breaking changes are announced via our regularly updated API changelog .
  - channel: email
    text: In case of breaking changes, we will proactively contact you to coordinate and support migration.
  breaking_change_definition:
    text: If we introduce breaking changes (e.g., removing or making fields mandatory), we’ll follow the deprecation process outlined below.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: six months
    text: We provide at least six months' notice before removing functionality or introducing breaking changes.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: 'Pliant-API-Version: 2.1.0'
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Pliant
provenance_date: '2026-11-10'
provider_name: Pliant
provider_slug: pliant
slug: pliant-deprecation-policy
source_date: '2026-11-10'
source_filename: pliant-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://customer-api.getpliant.com/docs/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Pliant\naid: pliant\nurl: https://customer-api.getpliant.com/docs/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: six months\n  text: We provide at least six months' notice before removing functionality or introducing breaking changes.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: All breaking and non-breaking changes are announced via our regularly updated API changelog .\n- channel: email\n  text: In case of breaking changes, we will proactively contact you to coordinate and support migration.\nheaders:\n  deprecation: null\n \
  \ sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: 'Pliant-API-Version: 2.1.0'\nbreaking_change_definition:\n  text: If we introduce breaking changes (e.g., removing or making fields mandatory), we’ll follow the deprecation\n    process outlined below.\n"
source_yaml_url: https://artifacts.apis.io/pliant/deprecation/pliant-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Pliant's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Payments
- Corporate Cards
- Card Issuing
- Spend Management
- Expense Management
- Fintech
- Cards-as-a-Service
- Banking as a Service
- Travel
- Accounting
---
