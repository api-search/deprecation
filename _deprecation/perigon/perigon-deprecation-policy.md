---
api_specs:
- filename: perigon-ai-advanced-search-api-openapi.yml
  format: yaml
  label: Perigon AI & Advanced Search API
  slug: perigon-ai-advanced-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-ai-advanced-search-api-openapi.yml
- filename: perigon-contact-points-api-openapi.yml
  format: yaml
  label: Perigon Contact Points API
  slug: perigon-contact-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-contact-points-api-openapi.yml
- filename: perigon-monitors-api-openapi.yml
  format: yaml
  label: Perigon Monitors API
  slug: perigon-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-monitors-api-openapi.yml
- filename: perigon-news-stories-api-openapi.yml
  format: yaml
  label: Perigon News & Stories API
  slug: perigon-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-news-stories-api-openapi.yml
- filename: perigon-source-groups-api-openapi.yml
  format: yaml
  label: Perigon Source Groups API
  slug: perigon-source-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-source-groups-api-openapi.yml
- filename: perigon-supplemental-endpoints-api-openapi.yml
  format: yaml
  label: Perigon Supplemental Endpoints API
  slug: perigon-supplemental-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-supplemental-endpoints-api-openapi.yml
- filename: perigon-utilities-api-openapi.yml
  format: yaml
  label: Perigon Utilities API
  slug: perigon-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-utilities-api-openapi.yml
- filename: perigon-watchlists-api-openapi.yml
  format: yaml
  label: Perigon Watchlists API
  slug: perigon-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-watchlists-api-openapi.yml
- filename: perigon-wikipedia-api-openapi.yml
  format: yaml
  label: Perigon Wikipedia API
  slug: perigon-wikipedia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigon/openapi/perigon-wikipedia-api-openapi.yml
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: We publish deprecations in the changelog and relevant API documentation.
  - channel: email
    text: Material notices may also be sent to account contacts.
  breaking_change_definition:
    text: A change that removes or renames a documented field, changes its meaning or type, makes an optional input required, or otherwise breaks a conforming integration requires a new major version unless it corrects a security or specification defect.
  headers:
    deprecation: true
    sunset: true
    text: During a deprecation period, affected responses may include the HTTP Deprecation header defined by RFC 9745.
  minimum_notice:
    period: 180 days
    text: For a generally available API version, Perigon intends to provide at least 180 days of notice before a planned shutdown.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: Perigon places the major API version in the URL, such as /v1/ .
    value: major version in URL path
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Perigon
provenance_date: '2026-11-10'
provider_name: Perigon
provider_slug: perigon
slug: perigon-deprecation-policy
source_date: '2026-11-10'
source_filename: perigon-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://perigon.io/api-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Perigon\naid: perigon\nurl: https://perigon.io/api-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 180 days\n  text: For a generally available API version, Perigon intends to provide at least 180 days of notice before a planned\n    shutdown.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: We publish deprecations in the changelog and relevant API documentation.\n- channel: email\n  text: Material notices may also be sent to account contacts.\nheaders:\n  deprecation: true\n  sunset: true\n  text: During a deprecation period, affected responses\
  \ may include the HTTP Deprecation header defined by RFC 9745.\nversioning_scheme:\n  value: major version in URL path\n  text: Perigon places the major API version in the URL, such as /v1/ .\nbreaking_change_definition:\n  text: A change that removes or renames a documented field, changes its meaning or type, makes an optional input\n    required, or otherwise breaks a conforming integration requires a new major version unless it corrects a security\n    or specification defect.\n"
source_yaml_url: https://artifacts.apis.io/perigon/deprecation/perigon-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Perigon's own page on 2026-11-10.
synthetic: false
tags:
- Company
- News
- Media Monitoring
- Search
- Artificial Intelligence
- Data
- MCP
- Webhook
---
