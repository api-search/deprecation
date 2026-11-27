---
api_specs:
- filename: appstorespy-app-store-api-openapi.yml
  format: yaml
  label: AppstoreSpy App Store API
  slug: appstorespy-app-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstorespy/openapi/appstorespy-app-store-api-openapi.yml
- filename: appstorespy-events-api-openapi.yml
  format: yaml
  label: AppstoreSpy Events API
  slug: appstorespy-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstorespy/openapi/appstorespy-events-api-openapi.yml
- filename: appstorespy-google-play-api-openapi.yml
  format: yaml
  label: AppstoreSpy Google Play API
  slug: appstorespy-google-play-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstorespy/openapi/appstorespy-google-play-api-openapi.yml
- filename: appstorespy-jobs-api-openapi.yml
  format: yaml
  label: AppstoreSpy Jobs API
  slug: appstorespy-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstorespy/openapi/appstorespy-jobs-api-openapi.yml
- filename: appstorespy-search-filter-v-2-api-openapi.yml
  format: yaml
  label: AppstoreSpy Search Filter v.2 API
  slug: appstorespy-search-filter-v-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstorespy/openapi/appstorespy-search-filter-v-2-api-openapi.yml
- filename: appstorespy-suggestions-api-openapi.yml
  format: yaml
  label: AppstoreSpy Suggestions API
  slug: appstorespy-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstorespy/openapi/appstorespy-suggestions-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: The changelog at https://api.appstorespy.com/changelog, which is the record of record and is machine-readable.
  - channel: email
    text: Account holders are contacted at the address on the account for a breaking change or a surface retirement.
  breaking_change_definition:
    text: Removing an endpoint, a field, a filter or a sort key; renaming any of them; changing a field's type; making an optional parameter required; narrowing an accepted set of values; changing the meaning of an existing field.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 90 days
    text: Breaking changes are announced in the changelog at least 90 days before they take effect.
  support_window:
    period: 12 months
    text: The /v1 surface stays callable for at least 12 months after a successor surface is announced.
  versioning_scheme:
    text: If a /v2 is introduced, /v1 remains callable for at least 12 months from the date /v2 is announced, and the announcement appears in the changelog.
    value: URL path (/v1, /v2)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: AppstoreSpy
provenance_date: '2026-11-09'
provider_name: AppstoreSpy
provider_slug: appstorespy
slug: appstorespy-deprecation-policy
source_date: '2026-11-09'
source_filename: appstorespy-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://api.appstorespy.com/deprecation-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: AppstoreSpy\naid: appstorespy\nurl: https://api.appstorespy.com/deprecation-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: Breaking changes are announced in the changelog at least 90 days before they take effect.\nsupport_window:\n  period: 12 months\n  text: The /v1 surface stays callable for at least 12 months after a successor surface is announced.\nannouncement_channels:\n- channel: changelog\n  text: The changelog at https://api.appstorespy.com/changelog, which is the record of record and is machine-readable.\n- channel: email\n  text: Account holders are contacted\
  \ at the address on the account for a breaking change or a surface retirement.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path (/v1, /v2)\n  text: If a /v2 is introduced, /v1 remains callable for at least 12 months from the date /v2 is announced, and\n    the announcement appears in the changelog.\nbreaking_change_definition:\n  text: Removing an endpoint, a field, a filter or a sort key; renaming any of them; changing a field's type; making\n    an optional parameter required; narrowing an accepted set of values; changing the meaning of an existing field.\n"
source_yaml_url: https://artifacts.apis.io/appstorespy/deprecation/appstorespy-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from AppstoreSpy's own page on 2026-11-09.
synthetic: false
tags:
- Mobile App
- App Store Optimization
- Market Intelligence
- App Analytics
- Google Play
- apple-app-store
- Reviews and Ratings
- download-revenue-estimates
- Marketing
---
