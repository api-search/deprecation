---
api_specs:
- filename: qonto-cards-api-openapi.yml
  format: yaml
  label: Qonto Cards API
  slug: qonto-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-cards-api-openapi.yml
- filename: qonto-client-invoices-api-openapi.yml
  format: yaml
  label: Qonto Client Invoices API
  slug: qonto-client-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-client-invoices-api-openapi.yml
- filename: qonto-internal-transfers-api-openapi.yml
  format: yaml
  label: Qonto Internal Transfers API
  slug: qonto-internal-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-internal-transfers-api-openapi.yml
- filename: qonto-international-transfers-api-openapi.yml
  format: yaml
  label: Qonto International Transfers API
  slug: qonto-international-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-international-transfers-api-openapi.yml
- filename: qonto-organizations-accounts-api-openapi.yml
  format: yaml
  label: Qonto Organizations & Accounts API
  slug: qonto-organizations-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-organizations-accounts-api-openapi.yml
- filename: qonto-payment-links-api-openapi.yml
  format: yaml
  label: Qonto Payment Links API
  slug: qonto-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-payment-links-api-openapi.yml
- filename: qonto-sepa-direct-debit-api-openapi.yml
  format: yaml
  label: Qonto SEPA Direct Debit API
  slug: qonto-sepa-direct-debit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-sepa-direct-debit-api-openapi.yml
- filename: qonto-sepa-transfers-api-openapi.yml
  format: yaml
  label: Qonto SEPA Transfers API
  slug: qonto-sepa-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-sepa-transfers-api-openapi.yml
- filename: qonto-supplier-invoices-api-openapi.yml
  format: yaml
  label: Qonto Supplier Invoices API
  slug: qonto-supplier-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-supplier-invoices-api-openapi.yml
- filename: qonto-terminals-api-openapi.yml
  format: yaml
  label: Qonto Terminals API
  slug: qonto-terminals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-terminals-api-openapi.yml
- filename: qonto-webhooks-api-openapi.yml
  format: yaml
  label: Qonto Webhooks API
  slug: qonto-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-webhooks-api-openapi.yml
- filename: qonto-oauth-api-openapi.yml
  format: yaml
  label: Qonto O Auth API
  slug: qonto-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-oauth-api-openapi.yml
- filename: qonto-transactions-and-statements-api-openapi.yml
  format: yaml
  label: Qonto Transactions and Statements API
  slug: qonto-transactions-and-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qonto/openapi/qonto-transactions-and-statements-api-openapi.yml
claim_count: 2
description: ''
doc:
  breaking_change_definition:
    text: Each time we introduce a breaking change, we release a new API version.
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
    text: 'You can access each version using the following URL structure: https://thirdparty.qonto.com/<api-version>'
    value: URL path version
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Qonto
provenance_date: '2026-11-10'
provider_name: Qonto
provider_slug: qonto
slug: qonto-deprecation-policy
source_date: '2026-11-10'
source_filename: qonto-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.qonto.com/api-reference/business-api/introduction/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Qonto\naid: qonto\nurl: https://docs.qonto.com/api-reference/business-api/introduction/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path version\n  text: 'You can access each version using the following URL structure: https://thirdparty.qonto.com/<api-version>'\nbreaking_change_definition:\n  text: Each time we introduce a breaking change, we release a new API version.\n"
source_yaml_url: https://artifacts.apis.io/qonto/deprecation/qonto-deprecation-policy.yml
stated_fields:
- versioning_scheme
- breaking_change_definition
summary_line: 2 quoted statements, read from Qonto's own page on 2026-11-10.
synthetic: false
tags:
- Business Banking
- Neobank
- Fintech
- Payments
- SEPA
- Open Banking
- EUR
- Europe
---
