---
api_specs:
- filename: viator-attraction-services-api-openapi.yml
  format: yaml
  label: Viator Attraction services API
  slug: viator-attraction-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-attraction-services-api-openapi.yml
- filename: viator-attractions-api-openapi.yml
  format: yaml
  label: Viator Attractions API
  slug: viator-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-attractions-api-openapi.yml
- filename: viator-auxiliary-api-openapi.yml
  format: yaml
  label: Viator Auxiliary API
  slug: viator-auxiliary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-auxiliary-api-openapi.yml
- filename: viator-availability-api-openapi.yml
  format: yaml
  label: Viator Availability API
  slug: viator-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-availability-api-openapi.yml
- filename: viator-booking-services-api-openapi.yml
  format: yaml
  label: Viator Booking services API
  slug: viator-booking-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-booking-services-api-openapi.yml
- filename: viator-bookings-api-openapi.yml
  format: yaml
  label: Viator Bookings API
  slug: viator-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-bookings-api-openapi.yml
- filename: viator-deprecated-api-openapi.yml
  format: yaml
  label: Viator Deprecated API
  slug: viator-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-deprecated-api-openapi.yml
- filename: viator-deprecated-services-api-openapi.yml
  format: yaml
  label: Viator Deprecated services API
  slug: viator-deprecated-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-deprecated-services-api-openapi.yml
- filename: viator-general-services-api-openapi.yml
  format: yaml
  label: Viator General services API
  slug: viator-general-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-general-services-api-openapi.yml
- filename: viator-payments-api-openapi.yml
  format: yaml
  label: Viator Payments API
  slug: viator-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-payments-api-openapi.yml
- filename: viator-product-services-api-openapi.yml
  format: yaml
  label: Viator Product services API
  slug: viator-product-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-product-services-api-openapi.yml
- filename: viator-products-api-openapi.yml
  format: yaml
  label: Viator Products API
  slug: viator-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-products-api-openapi.yml
- filename: viator-reservation-system-apis-api-openapi.yml
  format: yaml
  label: Viator Reservation system APIs API
  slug: viator-reservation-system-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-reservation-system-apis-api-openapi.yml
- filename: viator-support-services-api-openapi.yml
  format: yaml
  label: Viator Support services API
  slug: viator-support-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-support-services-api-openapi.yml
- filename: viator-taxonomy-services-api-openapi.yml
  format: yaml
  label: Viator Taxonomy services API
  slug: viator-taxonomy-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-taxonomy-services-api-openapi.yml
- filename: viator-utility-services-api-openapi.yml
  format: yaml
  label: Viator Utility services API
  slug: viator-utility-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-utility-services-api-openapi.yml
- filename: viator-viator-apis-api-openapi.yml
  format: yaml
  label: Viator APIs
  slug: viator-viator-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viator/openapi/viator-viator-apis-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: other
    text: Viator will inform partners about all version releases, including details about the new features available and any breaking changes that have been introduced.
  breaking_change_definition:
    text: 'The following types of change are considered breaking changes and will result in the release of an incremented version of this software:'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 12 months
    text: you will have a minimum of 12 months from the date of receiving notice of the change in which to modify your systems.
  support_window:
    period: 12 months
    text: Requests made to deprecated endpoint versions may result in a 400 Bad Request response after 12 months.
  versioning_scheme:
    text: Version numbers are global across all endpoints.
    value: global
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Viator
provenance_date: '2026-11-10'
provider_name: Viator
provider_slug: viator
slug: viator-deprecation-policy
source_date: '2026-11-10'
source_filename: viator-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.viator.com/partner-api/technical/#section/Localization/API-versioning-strategy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Viator\naid: viator\nurl: https://docs.viator.com/partner-api/technical/#section/Localization/API-versioning-strategy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\nminimum_notice:\n  period: 12 months\n  text: you will have a minimum of 12 months from the date of receiving notice of the change in which to modify\n    your systems.\nsupport_window:\n  period: 12 months\n  text: Requests made to deprecated endpoint versions may result in a 400 Bad Request response after 12 months.\nannouncement_channels:\n- channel: other\n  text: Viator will inform partners about all version releases, including details\
  \ about the new features available\n    and any breaking changes that have been introduced.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: global\n  text: Version numbers are global across all endpoints.\nbreaking_change_definition:\n  text: 'The following types of change are considered breaking changes and will result in the release of an incremented\n    version of this software:'\n"
source_yaml_url: https://artifacts.apis.io/viator/deprecation/viator-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Viator's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- United States
- Tours and Activities
- Experience
- OTA
- Booking
- Distribution
- Marketplace
- Affiliates
- Hospitality
---
