---
api_specs:
- filename: clearbank-accounts-api-openapi.yml
  format: yaml
  label: ClearBank Accounts API
  slug: clearbank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-accounts-api-openapi.yml
- filename: clearbank-createfxquoteendpoint-api-openapi.yml
  format: yaml
  label: ClearBank Create Fx Quote Endpoint API
  slug: clearbank-createfxquoteendpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-createfxquoteendpoint-api-openapi.yml
- filename: clearbank-customer-api-openapi.yml
  format: yaml
  label: ClearBank Customer API
  slug: clearbank-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-customer-api-openapi.yml
- filename: clearbank-customer-due-diligence-api-openapi.yml
  format: yaml
  label: ClearBank Customer Due Diligence API
  slug: clearbank-customer-due-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-customer-due-diligence-api-openapi.yml
- filename: clearbank-externalcrossbordercustomerpaymentsv4-api-openapi.yml
  format: yaml
  label: ClearBank External Cross Border Customer Payments V4 API
  slug: clearbank-externalcrossbordercustomerpaymentsv4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalcrossbordercustomerpaymentsv4-api-openapi.yml
- filename: clearbank-externalcustomerpaymentsv6-api-openapi.yml
  format: yaml
  label: ClearBank External Customer Payments V6 API
  slug: clearbank-externalcustomerpaymentsv6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalcustomerpaymentsv6-api-openapi.yml
- filename: clearbank-externalinstitutionpaymentsv6-api-openapi.yml
  format: yaml
  label: ClearBank External Institution Payments V6 API
  slug: clearbank-externalinstitutionpaymentsv6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalinstitutionpaymentsv6-api-openapi.yml
- filename: clearbank-externalreturnpaymentsv6-api-openapi.yml
  format: yaml
  label: ClearBank External Return Payments V6 API
  slug: clearbank-externalreturnpaymentsv6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-externalreturnpaymentsv6-api-openapi.yml
- filename: clearbank-fpspayments-api-openapi.yml
  format: yaml
  label: ClearBank Fps Payments API
  slug: clearbank-fpspayments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-fpspayments-api-openapi.yml
- filename: clearbank-fx-orders-api-openapi.yml
  format: yaml
  label: ClearBank Fx Orders API
  slug: clearbank-fx-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-fx-orders-api-openapi.yml
- filename: clearbank-payments-api-openapi.yml
  format: yaml
  label: ClearBank Payments API
  slug: clearbank-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-payments-api-openapi.yml
- filename: clearbank-retail-api-openapi.yml
  format: yaml
  label: ClearBank Retail API
  slug: clearbank-retail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-retail-api-openapi.yml
- filename: clearbank-sct-payments-api-openapi.yml
  format: yaml
  label: ClearBank SCT Payments API
  slug: clearbank-sct-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-sct-payments-api-openapi.yml
- filename: clearbank-secondaryreferencedata-api-openapi.yml
  format: yaml
  label: ClearBank Secondary Reference Data API
  slug: clearbank-secondaryreferencedata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-secondaryreferencedata-api-openapi.yml
- filename: clearbank-co-p-api-openapi.yml
  format: yaml
  label: ClearBank Co P API
  slug: clearbank-co-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbank/openapi/clearbank-co-p-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: email
    text: you will be issued a written notification 6 months prior to the date from which that version will no longer be supported
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 6 months
    text: If we decide to withdraw an endpoint or webhook, you will be issued a written notification 6 months prior to the date from which that version will no longer be supported.
  support_window:
    period: 12 months
    text: All endpoints and webhooks released by ClearBank will be supported for a minimum of 12 months before these are reviewed for withdrawal.
  versioning_scheme:
    text: Any changes to our API versioning approach will be communicated to you at least 6 months prior to implementation.
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: ClearBank
provenance_date: '2026-11-09'
provider_name: ClearBank
provider_slug: clearbank
slug: clearbank-deprecation-policy
source_date: '2026-11-09'
source_filename: clearbank-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://clearbank.github.io/uk/docs/api/support-life-cycle/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: ClearBank\naid: clearbank\nurl: https://clearbank.github.io/uk/docs/api/support-life-cycle/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6 months\n  text: If we decide to withdraw an endpoint or webhook, you will be issued a written notification 6 months prior\n    to the date from which that version will no longer be supported.\nsupport_window:\n  period: 12 months\n  text: All endpoints and webhooks released by ClearBank will be supported for a minimum of 12 months before these\n    are reviewed for withdrawal.\nannouncement_channels:\n- channel: email\n  text: you will be issued a written\
  \ notification 6 months prior to the date from which that version will no longer\n    be supported\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: Any changes to our API versioning approach will be communicated to you at least 6 months prior to implementation.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/clearbank/deprecation/clearbank-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
summary_line: 4 quoted statements, read from ClearBank's own page on 2026-11-09.
synthetic: false
tags:
- Financial Services
- Banking
- Banking as a Service
- Embedded Banking
- Payments
- Clearing
- Faster Payments
- CHAPS
- Multi-Currency
- Foreign Exchange
- Open Banking
- United Kingdom
- Fintech
---
