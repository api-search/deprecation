---
api_specs:
- filename: cloro-dev-async-api-openapi.yml
  format: yaml
  label: cloro Async API
  slug: cloro-dev-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-async-api-openapi.yml
- filename: cloro-dev-countries-api-openapi.yml
  format: yaml
  label: cloro Countries API
  slug: cloro-dev-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-countries-api-openapi.yml
- filename: cloro-dev-credits-api-openapi.yml
  format: yaml
  label: cloro Credits API
  slug: cloro-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-credits-api-openapi.yml
- filename: cloro-dev-monitor-api-openapi.yml
  format: yaml
  label: cloro Monitor API
  slug: cloro-dev-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-monitor-api-openapi.yml
- filename: cloro-dev-states-api-openapi.yml
  format: yaml
  label: cloro States API
  slug: cloro-dev-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-states-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: header
    text: A deprecated endpoint says so in its own responses
  breaking_change_definition:
    text: 'These never change inside a version: the meaning or type of an existing field'
  headers:
    deprecation: true
    sunset: true
    text: Sunset When the endpoint stops responding ( RFC 8594 )
  minimum_notice:
    period: six months
    text: There is a minimum of six months between the Deprecation date and the Sunset date on any generally available endpoint.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: The version is in the URL path.
    value: version in URL path (/v1/, /v2/)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: cloro
provenance_date: '2026-11-09'
provider_name: Cloro Incorporation Ltd.
provider_slug: cloro-dev
slug: cloro-dev-deprecation-policy
source_date: '2026-11-09'
source_filename: cloro-dev-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://cloro.dev/docs/guides/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: cloro\naid: cloro-dev\nurl: https://cloro.dev/docs/guides/versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: six months\n  text: There is a minimum of six months between the Deprecation date and the Sunset date on any generally available\n    endpoint.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: header\n  text: A deprecated endpoint says so in its own responses\nheaders:\n  deprecation: true\n  sunset: true\n  text: Sunset When the endpoint stops responding ( RFC 8594 )\nversioning_scheme:\n  value: version in URL path (/v1/, /v2/)\n  text: The version\
  \ is in the URL path.\nbreaking_change_definition:\n  text: 'These never change inside a version: the meaning or type of an existing field'\n"
source_yaml_url: https://artifacts.apis.io/cloro-dev/deprecation/cloro-dev-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 5 quoted statements, read from cloro's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Search
- Artificial Intelligence
- Web Scraping
- SERP
- Generative Engine Optimization
- SEO
- Brand Monitoring
- Market Research
- Data Extraction
- MCP
---
