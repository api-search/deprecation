---
api_specs:
- filename: fin-authentication-api-openapi.yml
  format: yaml
  label: Fin Authentication API
  slug: fin-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-authentication-api-openapi.yml
- filename: fin-balances-api-openapi.yml
  format: yaml
  label: Fin Balances API
  slug: fin-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-balances-api-openapi.yml
- filename: fin-beneficiaries-api-openapi.yml
  format: yaml
  label: Fin Beneficiaries API
  slug: fin-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-beneficiaries-api-openapi.yml
- filename: fin-catalogue-api-openapi.yml
  format: yaml
  label: Fin Catalogue API
  slug: fin-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-catalogue-api-openapi.yml
- filename: fin-customers-api-openapi.yml
  format: yaml
  label: Fin Customers API
  slug: fin-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-customers-api-openapi.yml
- filename: fin-transactions-api-openapi.yml
  format: yaml
  label: Fin Transactions API
  slug: fin-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transactions-api-openapi.yml
- filename: fin-virtual-accounts-api-openapi.yml
  format: yaml
  label: Fin Virtual Accounts API
  slug: fin-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-virtual-accounts-api-openapi.yml
- filename: fin-webhooks-api-openapi.yml
  format: yaml
  label: Fin Webhooks API
  slug: fin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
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
    text: Business customers — Use v2 for both creation and retrieval. Individual customers — Continue using v1 for both creation and retrieval.
    value: URL path versions (v1, v2, v3)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Fin
provenance_date: '2026-11-09'
provider_name: Fin
provider_slug: fin
slug: fin-deprecation-policy
source_date: '2026-11-09'
source_filename: fin-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developer.fin.com/changelogs/2026-04-20
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Fin\naid: fin\nurl: https://developer.fin.com/changelogs/2026-04-20\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path versions (v1, v2, v3)\n  text: Business customers — Use v2 for both creation and retrieval. Individual customers — Continue using v1 for\n    both creation and retrieval.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/fin/deprecation/fin-deprecation-policy.yml
stated_fields:
- versioning_scheme
summary_line: 1 quoted statement, read from Fin's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Cross-Border Payments
- Stablecoins
- Fintech
- Money Movement
- Foreign Exchange
- Virtual Accounts
- Cryptocurrency
---
