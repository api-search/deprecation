---
api_specs:
- filename: smartnews-ad-api-openapi.yml
  format: yaml
  label: SmartNews Ad API
  slug: smartnews-ad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-ad-api-openapi.yml
- filename: smartnews-ad-group-api-openapi.yml
  format: yaml
  label: SmartNews Ad Group API
  slug: smartnews-ad-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-ad-group-api-openapi.yml
- filename: smartnews-article-category-api-openapi.yml
  format: yaml
  label: SmartNews article category API
  slug: smartnews-article-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-article-category-api-openapi.yml
- filename: smartnews-campaign-api-openapi.yml
  format: yaml
  label: SmartNews Campaign API
  slug: smartnews-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-campaign-api-openapi.yml
- filename: smartnews-catalog-api-openapi.yml
  format: yaml
  label: SmartNews Catalog API
  slug: smartnews-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-catalog-api-openapi.yml
- filename: smartnews-channel-alias-label-api-openapi.yml
  format: yaml
  label: SmartNews channel alias label API
  slug: smartnews-channel-alias-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-channel-alias-label-api-openapi.yml
- filename: smartnews-custom-audience-api-openapi.yml
  format: yaml
  label: SmartNews Custom Audience API
  slug: smartnews-custom-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-custom-audience-api-openapi.yml
- filename: smartnews-developer-app-api-openapi.yml
  format: yaml
  label: SmartNews Developer App API
  slug: smartnews-developer-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-developer-app-api-openapi.yml
- filename: smartnews-insights-api-openapi.yml
  format: yaml
  label: SmartNews Insights API
  slug: smartnews-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-insights-api-openapi.yml
- filename: smartnews-interests-api-openapi.yml
  format: yaml
  label: SmartNews Interests API
  slug: smartnews-interests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-interests-api-openapi.yml
- filename: smartnews-locations-api-openapi.yml
  format: yaml
  label: SmartNews Locations API
  slug: smartnews-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-locations-api-openapi.yml
- filename: smartnews-media-file-api-openapi.yml
  format: yaml
  label: SmartNews Media File API
  slug: smartnews-media-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-media-file-api-openapi.yml
- filename: smartnews-pixel-api-openapi.yml
  format: yaml
  label: SmartNews Pixel API
  slug: smartnews-pixel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-pixel-api-openapi.yml
- filename: smartnews-smart-view-article-keyword-api-openapi.yml
  format: yaml
  label: SmartNews smart view article keyword API
  slug: smartnews-smart-view-article-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-smart-view-article-keyword-api-openapi.yml
- filename: smartnews-oauth-api-openapi.yml
  format: yaml
  label: SmartNews OAUTH API
  slug: smartnews-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartnews/openapi/smartnews-oauth-api-openapi.yml
claim_count: 3
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: API v2 will be sunset on June 30, 2026 (JST).
  breaking_change_definition:
    text: null
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: API v2 will be sunset on June 30, 2026 (JST).
  versioning_scheme:
    text: You must migrate to the equivalent api/ma/v3/* endpoint.
    value: api/ma/v3/*
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: SmartNews
provenance_date: '2026-11-10'
provider_name: SmartNews
provider_slug: smartnews
slug: smartnews-deprecation-policy
source_date: '2026-11-10'
source_filename: smartnews-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://ads.smartnews.com/developers/#section/How-to-Upgrade-From-Marketing-API-v2-to-v3
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: SmartNews\naid: smartnews\nurl: https://ads.smartnews.com/developers/#section/How-to-Upgrade-From-Marketing-API-v2-to-v3\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: API v2 will be sunset on June 30, 2026 (JST).\nannouncement_channels:\n- channel: changelog\n  text: API v2 will be sunset on June 30, 2026 (JST).\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: api/ma/v3/*\n  text: You must migrate to the equivalent api/ma/v3/* endpoint.\nbreaking_change_definition:\n  text:\
  \ null\n"
source_yaml_url: https://artifacts.apis.io/smartnews/deprecation/smartnews-deprecation-policy.yml
stated_fields:
- support_window
- announcement_channels
- versioning_scheme
summary_line: 3 quoted statements, read from SmartNews's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- News
- Advertising
- AdTech
- Marketing
- Media
- Campaign Management
---
