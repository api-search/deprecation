---
api_specs:
- filename: helcim-ach-payment-api-openapi.yml
  format: yaml
  label: Helcim ACH Payment API
  slug: helcim-ach-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-ach-payment-api-openapi.yml
- filename: helcim-card-batch-api-openapi.yml
  format: yaml
  label: Helcim Card Batch API
  slug: helcim-card-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-card-batch-api-openapi.yml
- filename: helcim-card-terminal-api-openapi.yml
  format: yaml
  label: Helcim Card Terminal API
  slug: helcim-card-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-card-terminal-api-openapi.yml
- filename: helcim-card-transaction-api-openapi.yml
  format: yaml
  label: Helcim Card Transaction API
  slug: helcim-card-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-card-transaction-api-openapi.yml
- filename: helcim-customer-api-openapi.yml
  format: yaml
  label: Helcim Customer API
  slug: helcim-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-customer-api-openapi.yml
- filename: helcim-device-api-openapi.yml
  format: yaml
  label: Helcim Device API
  slug: helcim-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-device-api-openapi.yml
- filename: helcim-general-api-openapi.yml
  format: yaml
  label: Helcim General API
  slug: helcim-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-general-api-openapi.yml
- filename: helcim-invoice-api-openapi.yml
  format: yaml
  label: Helcim Invoice API
  slug: helcim-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-invoice-api-openapi.yml
- filename: helcim-payment-api-openapi.yml
  format: yaml
  label: Helcim Payment API
  slug: helcim-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helcim/openapi/helcim-payment-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: dashboard
    text: communication of that deprecation will be made to merchants in our Helcim Integrations dashboard, our developer documentation, or potentially through merchant outreach if required.
  breaking_change_definition:
    text: the service will no longer be tested for breaking changes.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: Any end of life deadlines will be announced ahead of time.
  support_window:
    period: null
    text: Support of deprecated products is limited to current functionality with an understanding of any known issues leading to that products deprecation.
  versioning_scheme:
    text: Our recommendation is to always integrate with the most recent stable version of the Helcim API
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Helcim
provenance_date: '2026-11-09'
provider_name: Helcim
provider_slug: helcim
slug: helcim-deprecation-policy
source_date: '2026-11-09'
source_filename: helcim-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://devdocs.helcim.com/docs/api-versions-and-deprecation
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Helcim\naid: helcim\nurl: https://devdocs.helcim.com/docs/api-versions-and-deprecation\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: Any end of life deadlines will be announced ahead of time.\nsupport_window:\n  period: null\n  text: Support of deprecated products is limited to current functionality with an understanding of any known issues\n    leading to that products deprecation.\nannouncement_channels:\n- channel: dashboard\n  text: communication of that deprecation will be made to merchants in our Helcim Integrations dashboard, our developer\n    documentation, or potentially\
  \ through merchant outreach if required.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: Our recommendation is to always integrate with the most recent stable version of the Helcim API\nbreaking_change_definition:\n  text: the service will no longer be tested for breaking changes.\n"
source_yaml_url: https://artifacts.apis.io/helcim/deprecation/helcim-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Helcim's own page on 2026-11-09.
synthetic: false
tags:
- Payments
- Canada
- Payment Gateway
- Payment Processing
- Acquiring
- Merchant Services
- ACH
- Invoicing
- Payment Terminals
- Small Business
---
