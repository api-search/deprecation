---
api_specs:
- filename: s1-dev-account-api-openapi.yml
  format: yaml
  label: Search1API Account API
  slug: s1-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s1-dev/openapi/s1-dev-account-api-openapi.yml
- filename: s1-dev-crawl-api-openapi.yml
  format: yaml
  label: Search1API Crawl API
  slug: s1-dev-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s1-dev/openapi/s1-dev-crawl-api-openapi.yml
- filename: s1-dev-feedback-api-openapi.yml
  format: yaml
  label: Search1API Feedback API
  slug: s1-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s1-dev/openapi/s1-dev-feedback-api-openapi.yml
- filename: s1-dev-screenshot-api-openapi.yml
  format: yaml
  label: Search1API Screenshot API
  slug: s1-dev-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s1-dev/openapi/s1-dev-screenshot-api-openapi.yml
- filename: s1-dev-search-api-openapi.yml
  format: yaml
  label: Search1API Search API
  slug: s1-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s1-dev/openapi/s1-dev-search-api-openapi.yml
- filename: s1-dev-system-api-openapi.yml
  format: yaml
  label: Search1API System API
  slug: s1-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/s1-dev/openapi/s1-dev-system-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Removals are announced here first. When an endpoint or field has to go, this page and the product changelog announce it before the change ships.
  breaking_change_definition:
    text: Existing fields keep their name, type, and position.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: Removals are announced here first. When an endpoint or field has to go, this page and the product changelog announce it before the change ships.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: Search1API does not version its API URLs.
    value: unversioned HTTP API; semantic versioning for SDKs, CLI and MCP server
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Search1API
provenance_date: '2026-11-10'
provider_name: Search1API
provider_slug: s1-dev
slug: s1-dev-deprecation-policy
source_date: '2026-11-10'
source_filename: s1-dev-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://s1.dev/docs/changelog
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Search1API\naid: s1-dev\nurl: https://s1.dev/docs/changelog\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: Removals are announced here first. When an endpoint or field has to go, this page and the product changelog\n    announce it before the change ships.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: Removals are announced here first. When an endpoint or field has to go, this page and the product changelog\n    announce it before the change ships.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n\
  \  value: unversioned HTTP API; semantic versioning for SDKs, CLI and MCP server\n  text: Search1API does not version its API URLs.\nbreaking_change_definition:\n  text: Existing fields keep their name, type, and position.\n"
source_yaml_url: https://artifacts.apis.io/s1-dev/deprecation/s1-dev-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 4 quoted statements, read from Search1API's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Search
- Web Search
- Crawling
- Web Scraping
- News
- AI Agents
- MCP
- Agent Tools
- Data Extraction
- Screenshots
---
