---
api_specs:
- filename: appcharge-assets-api-openapi.yml
  format: yaml
  label: Appcharge Assets API
  slug: appcharge-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-assets-api-openapi.yml
- filename: appcharge-authentication-api-openapi.yml
  format: yaml
  label: Appcharge Authentication API
  slug: appcharge-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-authentication-api-openapi.yml
- filename: appcharge-badges-api-openapi.yml
  format: yaml
  label: Appcharge Badges API
  slug: appcharge-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-badges-api-openapi.yml
- filename: appcharge-coupons-api-openapi.yml
  format: yaml
  label: Appcharge Coupons API
  slug: appcharge-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-coupons-api-openapi.yml
- filename: appcharge-general-api-openapi.yml
  format: yaml
  label: Appcharge General API
  slug: appcharge-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-general-api-openapi.yml
- filename: appcharge-localization-api-openapi.yml
  format: yaml
  label: Appcharge Localization API
  slug: appcharge-localization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-localization-api-openapi.yml
- filename: appcharge-offer-designs-api-openapi.yml
  format: yaml
  label: Appcharge Offer Designs API
  slug: appcharge-offer-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-offer-designs-api-openapi.yml
- filename: appcharge-offers-api-openapi.yml
  format: yaml
  label: Appcharge Offers API
  slug: appcharge-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-offers-api-openapi.yml
- filename: appcharge-orders-api-openapi.yml
  format: yaml
  label: Appcharge Orders API
  slug: appcharge-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-orders-api-openapi.yml
- filename: appcharge-personalization-api-openapi.yml
  format: yaml
  label: Appcharge Personalization API
  slug: appcharge-personalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-personalization-api-openapi.yml
- filename: appcharge-popups-api-openapi.yml
  format: yaml
  label: Appcharge Popups API
  slug: appcharge-popups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-popups-api-openapi.yml
- filename: appcharge-portal-content-api-openapi.yml
  format: yaml
  label: Appcharge Portal Content API
  slug: appcharge-portal-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-portal-content-api-openapi.yml
- filename: appcharge-products-api-openapi.yml
  format: yaml
  label: Appcharge Products API
  slug: appcharge-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-products-api-openapi.yml
- filename: appcharge-promo-codes-api-openapi.yml
  format: yaml
  label: Appcharge Promo Codes API
  slug: appcharge-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-promo-codes-api-openapi.yml
- filename: appcharge-rolling-offers-api-openapi.yml
  format: yaml
  label: Appcharge Rolling Offers API
  slug: appcharge-rolling-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-rolling-offers-api-openapi.yml
- filename: appcharge-store-refresh-popups-api-openapi.yml
  format: yaml
  label: Appcharge Store Refresh Popups API
  slug: appcharge-store-refresh-popups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-store-refresh-popups-api-openapi.yml
- filename: appcharge-triggered-popups-api-openapi.yml
  format: yaml
  label: Appcharge Triggered Popups API
  slug: appcharge-triggered-popups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appcharge/openapi/appcharge-triggered-popups-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: See the Release Notes for a list of all the latest updates.
  - channel: other
    text: See the Deprecation Notices , detailing APIs scheduled for deprecation and their deprecation dates.
  breaking_change_definition:
    text: When a change qualifies as a breaking change, we introduce a new API version and provide a deprecation date, giving you time to transition to the new API version smoothly.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 6-month
    text: We provide a 6-month deprecation notice before retiring an API
  support_window:
    period: null
    text: During this period, the existing API version will continue to function as normal. Afterward, it will no longer be supported or accessible.
  versioning_scheme:
    text: 'New API versions are included in the endpoint URL using the following format: https://api.example.com/v{version_number}/{service}/{param_value}'
    value: URL path version (v{version_number}) and response version field
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Appcharge
provenance_date: '2026-11-09'
provider_name: Appcharge
provider_slug: appcharge
slug: appcharge-deprecation-policy
source_date: '2026-11-09'
source_filename: appcharge-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.appcharge.com/api-reference/versioning-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Appcharge\naid: appcharge\nurl: https://docs.appcharge.com/api-reference/versioning-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 6-month\n  text: We provide a 6-month deprecation notice before retiring an API\nsupport_window:\n  period: null\n  text: During this period, the existing API version will continue to function as normal. Afterward, it will no\n    longer be supported or accessible.\nannouncement_channels:\n- channel: changelog\n  text: See the Release Notes for a list of all the latest updates.\n- channel: other\n  text: See the Deprecation Notices , detailing APIs scheduled\
  \ for deprecation and their deprecation dates.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path version (v{version_number}) and response version field\n  text: 'New API versions are included in the endpoint URL using the following format: https://api.example.com/v{version_number}/{service}/{param_value}'\nbreaking_change_definition:\n  text: When a change qualifies as a breaking change, we introduce a new API version and provide a deprecation date,\n    giving you time to transition to the new API version smoothly.\n"
source_yaml_url: https://artifacts.apis.io/appcharge/deprecation/appcharge-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Appcharge's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Monetization
- Merchant of Record
- Mobile Games
- Gaming
- Checkout
- In-Game Purchases
- Web Store
- E-Commerce
---
