---
api_specs:
- filename: emerge-authentication-api-openapi.yml
  format: yaml
  label: Emerge Authentication API
  slug: emerge-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-authentication-api-openapi.yml
- filename: emerge-awards-api-openapi.yml
  format: yaml
  label: Emerge Awards API
  slug: emerge-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-awards-api-openapi.yml
- filename: emerge-network-partners-api-openapi.yml
  format: yaml
  label: Emerge Network Partners API
  slug: emerge-network-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-network-partners-api-openapi.yml
- filename: emerge-opportunities-api-openapi.yml
  format: yaml
  label: Emerge Opportunities API
  slug: emerge-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-opportunities-api-openapi.yml
- filename: emerge-options-api-openapi.yml
  format: yaml
  label: Emerge Options API
  slug: emerge-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-options-api-openapi.yml
- filename: emerge-shipments-api-openapi.yml
  format: yaml
  label: Emerge Shipments API
  slug: emerge-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-shipments-api-openapi.yml
- filename: emerge-tender-api-openapi.yml
  format: yaml
  label: Emerge Tender API
  slug: emerge-tender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-tender-api-openapi.yml
- filename: emerge-tenders-api-openapi.yml
  format: yaml
  label: Emerge Tenders API
  slug: emerge-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-tenders-api-openapi.yml
- filename: emerge-webhooks-api-openapi.yml
  format: yaml
  label: Emerge Webhooks API
  slug: emerge-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-webhooks-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: email
    text: integrating providers will be notified via email when a version or endpoint is being deprecated
  - channel: other
    text: Documentation will also be updated
  breaking_change_definition:
    text: Removing or renaming an API method or endpoint. Removing or renaming existing API request or response fields. Removing or renaming enumerated values. Changing the Error Response values.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: integrating providers will be notified via email when a version or endpoint is being deprecated
  support_window:
    period: 1 year
    text: Emerge will continue to support deprecated APIs for 1 year.
  versioning_scheme:
    text: Emerge APIs are versioned using a prefix in the endpoint URL.
    value: URL prefix
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Emerge
provenance_date: '2026-11-09'
provider_name: Emerge
provider_slug: emerge
slug: emerge-deprecation-policy
source_date: '2026-11-09'
source_filename: emerge-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://api-docs.emergemarket.io/#section/Get-Started/Compatibility-Policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Emerge\naid: emerge\nurl: https://api-docs.emergemarket.io/#section/Get-Started/Compatibility-Policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\nminimum_notice:\n  period: null\n  text: integrating providers will be notified via email when a version or endpoint is being deprecated\nsupport_window:\n  period: 1 year\n  text: Emerge will continue to support deprecated APIs for 1 year.\nannouncement_channels:\n- channel: email\n  text: integrating providers will be notified via email when a version or endpoint is being deprecated\n- channel: other\n  text: Documentation will also be updated\nheaders:\n\
  \  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL prefix\n  text: Emerge APIs are versioned using a prefix in the endpoint URL.\nbreaking_change_definition:\n  text: Removing or renaming an API method or endpoint. Removing or renaming existing API request or response fields.\n    Removing or renaming enumerated values. Changing the Error Response values.\n"
source_yaml_url: https://artifacts.apis.io/emerge/deprecation/emerge-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Emerge's own page on 2026-11-09.
synthetic: false
tags:
- Freight
- Logistics
- Transportation
- Supply Chain
- Procurement
- Trucking
- Freight Marketplace
- Transportation Management
- Shipping
- rate-benchmarking
- Webhook
- B2B Marketplace
---
