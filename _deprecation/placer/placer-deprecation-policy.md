---
api_specs:
- filename: placer-account-info-api-openapi.yml
  format: yaml
  label: Placer Account Info API
  slug: placer-account-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-account-info-api-openapi.yml
- filename: placer-loyalty-reports-api-openapi.yml
  format: yaml
  label: Placer Loyalty Reports API
  slug: placer-loyalty-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-loyalty-reports-api-openapi.yml
- filename: placer-manage-pois-api-openapi.yml
  format: yaml
  label: Placer Manage POIs API
  slug: placer-manage-pois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-manage-pois-api-openapi.yml
- filename: placer-ranking-reports-api-openapi.yml
  format: yaml
  label: Placer Ranking Reports API
  slug: placer-ranking-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-ranking-reports-api-openapi.yml
- filename: placer-retail-sales-reports-api-openapi.yml
  format: yaml
  label: Placer Retail Sales Reports API
  slug: placer-retail-sales-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-retail-sales-reports-api-openapi.yml
- filename: placer-trade-area-reports-api-openapi.yml
  format: yaml
  label: Placer Trade Area Reports API
  slug: placer-trade-area-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-trade-area-reports-api-openapi.yml
- filename: placer-visitor-journey-reports-api-openapi.yml
  format: yaml
  label: Placer Visitor Journey Reports API
  slug: placer-visitor-journey-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-visitor-journey-reports-api-openapi.yml
- filename: placer-visits-reports-api-openapi.yml
  format: yaml
  label: Placer Visits Reports API
  slug: placer-visits-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/placer/openapi/placer-visits-reports-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: email
    text: Developers will be notified of additions, changes, deprecations, and retirements to the Placer API via email announcements
  - channel: changelog
    text: Once released, all changes will be documented in our changelog .
  breaking_change_definition:
    text: A breaking change requires developers to change their code to maintain existing functionality in their app.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: Versions will remain in a deprecated state for a period of time, after which they will be retired.
  versioning_scheme:
    text: Versioning for the placer API is represented by version numbers declared in the route path for our endpoints
    value: URL path version numbers
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Placer
provenance_date: '2026-11-10'
provider_name: Placer
provider_slug: placer
slug: placer-deprecation-policy
source_date: '2026-11-10'
source_filename: placer-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.placer.ai/reference/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Placer\naid: placer\nurl: https://docs.placer.ai/reference/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: Versions will remain in a deprecated state for a period of time, after which they will be retired.\nannouncement_channels:\n- channel: email\n  text: Developers will be notified of additions, changes, deprecations, and retirements to the Placer API via email\n    announcements\n- channel: changelog\n  text: Once released, all changes will be documented in our changelog .\nheaders:\n  deprecation: null\n  sunset: null\n\
  \  text: null\nversioning_scheme:\n  value: URL path version numbers\n  text: Versioning for the placer API is represented by version numbers declared in the route path for our endpoints\nbreaking_change_definition:\n  text: A breaking change requires developers to change their code to maintain existing functionality in their app.\n"
source_yaml_url: https://artifacts.apis.io/placer/deprecation/placer-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from Placer's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Location Analytics
- Foot Traffic
- Geospatial
- Retail Analytics
- Real Estate
- Consumer Insights
- Data
---
