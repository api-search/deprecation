---
api_specs:
- filename: plaid-plaid-api-openapi.yml
  format: yaml
  label: Plaid API
  slug: plaid-plaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaid/openapi/plaid-plaid-api-openapi.yml
- filename: plaid-account-information-api-openapi.yml
  format: yaml
  label: Plaid Account Information API
  slug: plaid-account-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaid/openapi/plaid-account-information-api-openapi.yml
- filename: plaid-account-statements-api-openapi.yml
  format: yaml
  label: Plaid Account Statements API
  slug: plaid-account-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaid/openapi/plaid-account-statements-api-openapi.yml
- filename: plaid-account-transactions-api-openapi.yml
  format: yaml
  label: Plaid Account Transactions API
  slug: plaid-account-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaid/openapi/plaid-account-transactions-api-openapi.yml
- filename: plaid-asset-transfer-networks-information-api-openapi.yml
  format: yaml
  label: Plaid Asset Transfer Networks Information API
  slug: plaid-asset-transfer-networks-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaid/openapi/plaid-asset-transfer-networks-information-api-openapi.yml
- filename: plaid-payment-networks-information-api-openapi.yml
  format: yaml
  label: Plaid Payment Networks Information API
  slug: plaid-payment-networks-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaid/openapi/plaid-payment-networks-information-api-openapi.yml
- filename: plaid-personal-information-api-openapi.yml
  format: yaml
  label: Plaid Personal Information API
  slug: plaid-personal-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plaid/openapi/plaid-personal-information-api-openapi.yml
claim_count: 3
description: ''
doc:
  breaking_change_definition:
    text: Whenever we make a backwards-incompatible change to a general availability, non-beta product, we release a new API version to avoid causing breakages for existing developers.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 30 days
    text: APIs for beta products are subject to breaking changes without versioning, with 30 days notice.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: Whenever we make a backwards-incompatible change to a general availability, non-beta product, we release a new API version to avoid causing breakages for existing developers.
    value: date-stamped versions (YYYY-MM-DD)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Plaid
provenance_date: '2026-11-10'
provider_name: Plaid
provider_slug: plaid
slug: plaid-deprecation-policy
source_date: '2026-11-10'
source_filename: plaid-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://plaid.com/docs/api/versioning/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Plaid\naid: plaid\nurl: https://plaid.com/docs/api/versioning/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 30 days\n  text: APIs for beta products are subject to breaking changes without versioning, with 30 days notice.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: date-stamped versions (YYYY-MM-DD)\n  text: Whenever we make a backwards-incompatible change to a general availability, non-beta product, we release\n    a new API version to avoid causing breakages for existing developers.\n\
  breaking_change_definition:\n  text: Whenever we make a backwards-incompatible change to a general availability, non-beta product, we release\n    a new API version to avoid causing breakages for existing developers.\n"
source_yaml_url: https://artifacts.apis.io/plaid/deprecation/plaid-deprecation-policy.yml
stated_fields:
- minimum_notice
- versioning_scheme
- breaking_change_definition
summary_line: 3 quoted statements, read from Plaid's own page on 2026-11-10.
synthetic: false
tags:
- Finance
- Fintech
- Open Banking
- Bank Accounts
- Data Aggregation
- Payments
- United States
---
