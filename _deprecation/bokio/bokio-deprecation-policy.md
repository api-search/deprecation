---
api_specs:
- filename: bokio-authorization-api-openapi.yml
  format: yaml
  label: Bokio Authorization API
  slug: bokio-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-authorization-api-openapi.yml
- filename: bokio-bank-payments-api-openapi.yml
  format: yaml
  label: Bokio Bank Payments API
  slug: bokio-bank-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-bank-payments-api-openapi.yml
- filename: bokio-chart-of-accounts-api-openapi.yml
  format: yaml
  label: Bokio Chart Of Accounts API
  slug: bokio-chart-of-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-chart-of-accounts-api-openapi.yml
- filename: bokio-company-information-api-openapi.yml
  format: yaml
  label: Bokio Company Information API
  slug: bokio-company-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-company-information-api-openapi.yml
- filename: bokio-connections-api-openapi.yml
  format: yaml
  label: Bokio Connections API
  slug: bokio-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-connections-api-openapi.yml
- filename: bokio-credit-notes-api-openapi.yml
  format: yaml
  label: Bokio Credit Notes API
  slug: bokio-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-credit-notes-api-openapi.yml
- filename: bokio-customers-api-openapi.yml
  format: yaml
  label: Bokio Customers API
  slug: bokio-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-customers-api-openapi.yml
- filename: bokio-fiscal-years-api-openapi.yml
  format: yaml
  label: Bokio Fiscal Years API
  slug: bokio-fiscal-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-fiscal-years-api-openapi.yml
- filename: bokio-invoices-api-openapi.yml
  format: yaml
  label: Bokio Invoices API
  slug: bokio-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-invoices-api-openapi.yml
- filename: bokio-items-api-openapi.yml
  format: yaml
  label: Bokio Items API
  slug: bokio-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-items-api-openapi.yml
- filename: bokio-journal-entries-api-openapi.yml
  format: yaml
  label: Bokio Journal Entries API
  slug: bokio-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-journal-entries-api-openapi.yml
- filename: bokio-sie-files-api-openapi.yml
  format: yaml
  label: Bokio Sie Files API
  slug: bokio-sie-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-sie-files-api-openapi.yml
- filename: bokio-supplier-invoices-api-openapi.yml
  format: yaml
  label: Bokio Supplier Invoices API
  slug: bokio-supplier-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-supplier-invoices-api-openapi.yml
- filename: bokio-suppliers-api-openapi.yml
  format: yaml
  label: Bokio Suppliers API
  slug: bokio-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-suppliers-api-openapi.yml
- filename: bokio-tag-groups-api-openapi.yml
  format: yaml
  label: Bokio Tag Groups API
  slug: bokio-tag-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-tag-groups-api-openapi.yml
- filename: bokio-uploads-api-openapi.yml
  format: yaml
  label: Bokio Uploads API
  slug: bokio-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bokio/openapi/bokio-uploads-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: email
    text: We will announce deprecation dates via our developer mailing list and the Developer Portal.
  breaking_change_definition:
    text: Removing operation ❌ Breaking
  headers:
    deprecation: true
    sunset: null
    text: 'Bokio-Api-Deprecated-Versions : This header will list any versions that are deprecated.'
  minimum_notice:
    period: 3 months
    text: This timeframe will be clearly communicated and will initially be 3 months .
  support_window:
    period: null
    text: Deprecated versions receive critical security patches and high-priority bug fixes but no new features.
  versioning_scheme:
    text: Bokio API versions are indicated within the URL path.
    value: URL path major version
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Bokio
provenance_date: '2026-11-09'
provider_name: Bokio
provider_slug: bokio
slug: bokio-deprecation-policy
source_date: '2026-11-09'
source_filename: bokio-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.bokio.se/reference/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Bokio\naid: bokio\nurl: https://docs.bokio.se/reference/versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 3 months\n  text: This timeframe will be clearly communicated and will initially be 3 months .\nsupport_window:\n  period: null\n  text: Deprecated versions receive critical security patches and high-priority bug fixes but no new features.\nannouncement_channels:\n- channel: email\n  text: We will announce deprecation dates via our developer mailing list and the Developer Portal.\nheaders:\n  deprecation: true\n  sunset: null\n  text: 'Bokio-Api-Deprecated-Versions : This header will\
  \ list any versions that are deprecated.'\nversioning_scheme:\n  value: URL path major version\n  text: Bokio API versions are indicated within the URL path.\nbreaking_change_definition:\n  text: Removing operation ❌ Breaking\n"
source_yaml_url: https://artifacts.apis.io/bokio/deprecation/bokio-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Bokio's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Accounting
- Bookkeeping
- Invoicing
- Payments
- Sweden
- Small Business
- OAuth
- Authentication
---
