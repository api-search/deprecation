---
api_specs:
- filename: seismic-content-analytics-api-openapi.yml
  format: yaml
  label: Seismic Content Analytics API
  slug: seismic-content-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-content-analytics-api-openapi.yml
- filename: seismic-content-api-openapi.yml
  format: yaml
  label: Seismic Content API
  slug: seismic-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-content-api-openapi.yml
- filename: seismic-content-profiles-api-openapi.yml
  format: yaml
  label: Seismic Content Profiles API
  slug: seismic-content-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-content-profiles-api-openapi.yml
- filename: seismic-content-properties-api-openapi.yml
  format: yaml
  label: Seismic Content Properties API
  slug: seismic-content-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-content-properties-api-openapi.yml
- filename: seismic-data-sources-api-openapi.yml
  format: yaml
  label: Seismic Data Sources API
  slug: seismic-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-data-sources-api-openapi.yml
- filename: seismic-delivery-analytics-api-openapi.yml
  format: yaml
  label: Seismic Delivery Analytics API
  slug: seismic-delivery-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-delivery-analytics-api-openapi.yml
- filename: seismic-delivery-api-openapi.yml
  format: yaml
  label: Seismic Delivery API
  slug: seismic-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-delivery-api-openapi.yml
- filename: seismic-folders-api-openapi.yml
  format: yaml
  label: Seismic Folders API
  slug: seismic-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-folders-api-openapi.yml
- filename: seismic-generation-jobs-api-openapi.yml
  format: yaml
  label: Seismic Generation Jobs API
  slug: seismic-generation-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-generation-jobs-api-openapi.yml
- filename: seismic-groups-api-openapi.yml
  format: yaml
  label: Seismic Groups API
  slug: seismic-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-groups-api-openapi.yml
- filename: seismic-livedocs-api-openapi.yml
  format: yaml
  label: Seismic LiveDocs API
  slug: seismic-livedocs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-livedocs-api-openapi.yml
- filename: seismic-reports-api-openapi.yml
  format: yaml
  label: Seismic Reports API
  slug: seismic-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-reports-api-openapi.yml
- filename: seismic-roles-api-openapi.yml
  format: yaml
  label: Seismic Roles API
  slug: seismic-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-roles-api-openapi.yml
- filename: seismic-teams-api-openapi.yml
  format: yaml
  label: Seismic Teams API
  slug: seismic-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-teams-api-openapi.yml
- filename: seismic-templates-api-openapi.yml
  format: yaml
  label: Seismic Templates API
  slug: seismic-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-templates-api-openapi.yml
- filename: seismic-user-analytics-api-openapi.yml
  format: yaml
  label: Seismic User Analytics API
  slug: seismic-user-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-user-analytics-api-openapi.yml
- filename: seismic-users-api-openapi.yml
  format: yaml
  label: Seismic Users API
  slug: seismic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seismic/openapi/seismic-users-api-openapi.yml
claim_count: 3
description: ''
doc:
  breaking_change_definition:
    text: No new input will be added on a particular API version that would cause prior use of the API to fail, however, new optional fields can be added from time to time.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: 1 to 12 months
    text: In general, a route will continue to be available for anywhere from 1 to 12 months after announcing deprecation depending on the severity of the change.
  versioning_scheme:
    text: Each route should be considered to be versioned independently of all other routes, although in practice, many routes will version together
    value: per-route versioning
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Seismic
provenance_date: '2026-11-10'
provider_name: Seismic
provider_slug: seismic
slug: seismic-deprecation-policy
source_date: '2026-11-10'
source_filename: seismic-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developer.seismic.com/seismicsoftware/reference/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Seismic\naid: seismic\nurl: https://developer.seismic.com/seismicsoftware/reference/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: 1 to 12 months\n  text: In general, a route will continue to be available for anywhere from 1 to 12 months after announcing deprecation\n    depending on the severity of the change.\nannouncement_channels: []\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: per-route versioning\n  text: Each route should be considered to be versioned independently of all other routes,\
  \ although in practice,\n    many routes will version together\nbreaking_change_definition:\n  text: No new input will be added on a particular API version that would cause prior use of the API to fail, however,\n    new optional fields can be added from time to time.\n"
source_yaml_url: https://artifacts.apis.io/seismic/deprecation/seismic-deprecation-policy.yml
stated_fields:
- support_window
- versioning_scheme
- breaking_change_definition
summary_line: 3 quoted statements, read from Seismic's own page on 2026-11-10.
synthetic: false
tags:
- Sales Enablement
- Content Management
- Document Generation
- Sales Content
- Buyer Engagement
- Revenue Enablement
- Analytics
- Learning
- SCIM
- MCP
---
