---
api_specs:
- filename: dealroom-aggregate-api-openapi.yml
  format: yaml
  label: Dealroom Aggregate API
  slug: dealroom-aggregate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-aggregate-api-openapi.yml
- filename: dealroom-companies-api-openapi.yml
  format: yaml
  label: Dealroom Companies API
  slug: dealroom-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-companies-api-openapi.yml
- filename: dealroom-discovery-api-openapi.yml
  format: yaml
  label: Dealroom Discovery API
  slug: dealroom-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-discovery-api-openapi.yml
- filename: dealroom-entities-api-openapi.yml
  format: yaml
  label: Dealroom Entities API
  slug: dealroom-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-entities-api-openapi.yml
- filename: dealroom-filters-api-openapi.yml
  format: yaml
  label: Dealroom Filters API
  slug: dealroom-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-filters-api-openapi.yml
- filename: dealroom-founders-api-openapi.yml
  format: yaml
  label: Dealroom Founders API
  slug: dealroom-founders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-founders-api-openapi.yml
- filename: dealroom-funds-api-openapi.yml
  format: yaml
  label: Dealroom Funds API
  slug: dealroom-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-funds-api-openapi.yml
- filename: dealroom-government-ngo-api-openapi.yml
  format: yaml
  label: Dealroom Government & NGO API
  slug: dealroom-government-ngo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-government-ngo-api-openapi.yml
- filename: dealroom-health-api-openapi.yml
  format: yaml
  label: Dealroom Health API
  slug: dealroom-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-health-api-openapi.yml
- filename: dealroom-investors-api-openapi.yml
  format: yaml
  label: Dealroom Investors API
  slug: dealroom-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-investors-api-openapi.yml
- filename: dealroom-jobs-api-openapi.yml
  format: yaml
  label: Dealroom Jobs API
  slug: dealroom-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-jobs-api-openapi.yml
- filename: dealroom-news-api-openapi.yml
  format: yaml
  label: Dealroom News API
  slug: dealroom-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-news-api-openapi.yml
- filename: dealroom-notes-api-openapi.yml
  format: yaml
  label: Dealroom Notes API
  slug: dealroom-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-notes-api-openapi.yml
- filename: dealroom-people-api-openapi.yml
  format: yaml
  label: Dealroom People API
  slug: dealroom-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-people-api-openapi.yml
- filename: dealroom-search-api-openapi.yml
  format: yaml
  label: Dealroom Search API
  slug: dealroom-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-search-api-openapi.yml
- filename: dealroom-transactions-api-openapi.yml
  format: yaml
  label: Dealroom Transactions API
  slug: dealroom-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-transactions-api-openapi.yml
- filename: dealroom-universities-api-openapi.yml
  format: yaml
  label: Dealroom Universities API
  slug: dealroom-universities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-universities-api-openapi.yml
- filename: dealroom-valuations-api-openapi.yml
  format: yaml
  label: Dealroom Valuations API
  slug: dealroom-valuations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-valuations-api-openapi.yml
- filename: dealroom-time-series-api-openapi.yml
  format: yaml
  label: Dealroom Time Series API
  slug: dealroom-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealroom/openapi/dealroom-time-series-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Every breaking change is recorded on the [Changelog](https://developers.dealroom.co/changelog.md) tab, published with the release that ships it.
  - channel: header
    text: as soon as a newer version supersedes the one you have pinned, every response carries `Deprecation` and `Sunset` headers
  breaking_change_definition:
    text: Every breaking change is assigned a calendar date.
  headers:
    deprecation: true
    sunset: true
    text: '`Deprecation` and `Sunset` only appear when you''re on an older version than the latest.'
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 30 days
    text: A pinned version is supported for **30 days** past the date it is superseded.
  versioning_scheme:
    text: The Dealroom API uses **date-based versioning** (Stripe-style).
    value: date-based (YYYY-MM-DD)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Dealroom
provenance_date: '2026-11-09'
provider_name: Dealroom
provider_slug: dealroom
slug: dealroom-deprecation-policy
source_date: '2026-11-09'
source_filename: dealroom-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developers.dealroom.co/concepts/versioning.md#response-headers
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Dealroom\naid: dealroom\nurl: https://developers.dealroom.co/concepts/versioning.md#response-headers\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 30 days\n  text: A pinned version is supported for **30 days** past the date it is superseded.\nannouncement_channels:\n- channel: changelog\n  text: Every breaking change is recorded on the [Changelog](https://developers.dealroom.co/changelog.md) tab, published\n    with the release that ships it.\n- channel: header\n  text: as soon as a newer version supersedes the one you have pinned, every response\
  \ carries `Deprecation` and\n    `Sunset` headers\nheaders:\n  deprecation: true\n  sunset: true\n  text: '`Deprecation` and `Sunset` only appear when you''re on an older version than the latest.'\nversioning_scheme:\n  value: date-based (YYYY-MM-DD)\n  text: The Dealroom API uses **date-based versioning** (Stripe-style).\nbreaking_change_definition:\n  text: Every breaking change is assigned a calendar date.\n"
source_yaml_url: https://artifacts.apis.io/dealroom/deprecation/dealroom-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Dealroom's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
