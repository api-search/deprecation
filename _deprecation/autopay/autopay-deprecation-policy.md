---
api_specs:
- filename: autopay-accounting-api-openapi.yml
  format: yaml
  label: Autopay Accounting API
  slug: autopay-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-accounting-api-openapi.yml
- filename: autopay-booking-api-openapi.yml
  format: yaml
  label: Autopay Booking API
  slug: autopay-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-booking-api-openapi.yml
- filename: autopay-customer-club-api-openapi.yml
  format: yaml
  label: Autopay Customer Club API
  slug: autopay-customer-club-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-customer-club-api-openapi.yml
- filename: autopay-fleet-api-openapi.yml
  format: yaml
  label: Autopay Fleet API
  slug: autopay-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-fleet-api-openapi.yml
- filename: autopay-parking-api-openapi.yml
  format: yaml
  label: Autopay Parking API
  slug: autopay-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-parking-api-openapi.yml
- filename: autopay-payment-api-openapi.yml
  format: yaml
  label: Autopay Payment API
  slug: autopay-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-payment-api-openapi.yml
- filename: autopay-permit-api-openapi.yml
  format: yaml
  label: Autopay Permit API
  slug: autopay-permit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-permit-api-openapi.yml
- filename: autopay-statistics-api-openapi.yml
  format: yaml
  label: Autopay Statistics API
  slug: autopay-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-statistics-api-openapi.yml
- filename: autopay-status-api-openapi.yml
  format: yaml
  label: Autopay Status API
  slug: autopay-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-status-api-openapi.yml
- filename: autopay-vehicle-api-openapi.yml
  format: yaml
  label: Autopay Vehicle API
  slug: autopay-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-vehicle-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: other
    text: Published on this webpage
  - channel: other
    text: Sent to all Integrators’ Technical Contact Persons.
  - channel: other
    text: Sent to all Autopay Operators.
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 6 months
    text: As per Autopay’s API Usage Agreement all breaking changes are published 6 months prior to release.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: All endpoints should have /fleet/v2/ in the path.
    value: path version segment
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Autopay
provenance_date: '2026-11-09'
provider_name: Autopay
provider_slug: autopay
slug: autopay-deprecation-policy
source_date: '2026-11-09'
source_filename: autopay-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developer.autopay.io/api_deprecation/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Autopay\naid: autopay\nurl: https://developer.autopay.io/api_deprecation/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6 months\n  text: As per Autopay’s API Usage Agreement all breaking changes are published 6 months prior to release.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: other\n  text: Published on this webpage\n- channel: other\n  text: Sent to all Integrators’ Technical Contact Persons.\n- channel: other\n  text: Sent to all Autopay Operators.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: path version\
  \ segment\n  text: All endpoints should have /fleet/v2/ in the path.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/autopay/deprecation/autopay-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- versioning_scheme
summary_line: 5 quoted statements, read from Autopay's own page on 2026-11-09.
synthetic: false
tags:
- Parking
- Parking Payments
- Fleet Management
- Permits
- Parking Operators
- Norway
---
