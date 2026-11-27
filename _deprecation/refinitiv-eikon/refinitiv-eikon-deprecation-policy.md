---
api_specs:
- filename: refinitiv-eikon-asyncapi.yml
  format: yaml
  label: LSEG WebSocket API
  slug: lseg-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/refinitiv-eikon/asyncapi/refinitiv-eikon-asyncapi.yml
- filename: refinitiv-eikon-authentication-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Authentication API
  slug: refinitiv-eikon-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-authentication-api-openapi.yml
- filename: refinitiv-eikon-esg-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon ESG API
  slug: refinitiv-eikon-esg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-esg-api-openapi.yml
- filename: refinitiv-eikon-extractions-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Extractions API
  slug: refinitiv-eikon-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-extractions-api-openapi.yml
- filename: refinitiv-eikon-files-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Files API
  slug: refinitiv-eikon-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-files-api-openapi.yml
- filename: refinitiv-eikon-historical-pricing-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Historical Pricing API
  slug: refinitiv-eikon-historical-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-historical-pricing-api-openapi.yml
- filename: refinitiv-eikon-instrument-lists-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Instrument Lists API
  slug: refinitiv-eikon-instrument-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-instrument-lists-api-openapi.yml
- filename: refinitiv-eikon-jobs-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Jobs API
  slug: refinitiv-eikon-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-jobs-api-openapi.yml
- filename: refinitiv-eikon-news-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon News API
  slug: refinitiv-eikon-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-news-api-openapi.yml
- filename: refinitiv-eikon-on-demand-extractions-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon On-Demand Extractions API
  slug: refinitiv-eikon-on-demand-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-on-demand-extractions-api-openapi.yml
- filename: refinitiv-eikon-report-templates-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Report Templates API
  slug: refinitiv-eikon-report-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-report-templates-api-openapi.yml
- filename: refinitiv-eikon-schedules-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Schedules API
  slug: refinitiv-eikon-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-schedules-api-openapi.yml
- filename: refinitiv-eikon-search-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Search API
  slug: refinitiv-eikon-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-search-api-openapi.yml
- filename: refinitiv-eikon-streaming-pricing-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Streaming Pricing API
  slug: refinitiv-eikon-streaming-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-streaming-pricing-api-openapi.yml
- filename: refinitiv-eikon-symbology-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Symbology API
  slug: refinitiv-eikon-symbology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-symbology-api-openapi.yml
claim_count: 1
description: ''
doc:
  announcement_channels:
  - channel: header
    text: At midnight GMT, 30 June 2025, Eikon will be withdrawn from the product line of LSEG, and the service will cease.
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
    text: null
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Refinitiv Eikon
provenance_date: '2026-11-10'
provider_name: Refinitiv Eikon
provider_slug: refinitiv-eikon
slug: refinitiv-eikon-deprecation-policy
source_date: '2026-11-10'
source_filename: refinitiv-eikon-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developers.lseg.com/en/api-catalog/eikon/side-by-side-integration
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Refinitiv Eikon\naid: refinitiv-eikon\nurl: https://developers.lseg.com/en/api-catalog/eikon/side-by-side-integration\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: header\n  text: At midnight GMT, 30 June 2025, Eikon will be withdrawn from the product line of LSEG, and the service will\n    cease.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/refinitiv-eikon/deprecation/refinitiv-eikon-deprecation-policy.yml
stated_fields:
- announcement_channels
summary_line: 1 quoted statement, read from Refinitiv Eikon's own page on 2026-11-10.
synthetic: false
tags:
- Analytics
- Financial Data
- Financial News
- Market Data
- Real-Time Data
- Trading
- Real-Time
---
