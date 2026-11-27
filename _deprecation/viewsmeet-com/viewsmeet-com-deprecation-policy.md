---
api_specs:
- filename: viewsmeet-com-agent-api-openapi.yml
  format: yaml
  label: ViewsMeet Agent API
  slug: viewsmeet-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-agent-api-openapi.yml
- filename: viewsmeet-com-agents-api-openapi.yml
  format: yaml
  label: ViewsMeet Agents API
  slug: viewsmeet-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-agents-api-openapi.yml
- filename: viewsmeet-com-assessments-api-openapi.yml
  format: yaml
  label: ViewsMeet Assessments API
  slug: viewsmeet-com-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-assessments-api-openapi.yml
- filename: viewsmeet-com-connections-api-openapi.yml
  format: yaml
  label: ViewsMeet Connections API
  slug: viewsmeet-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-connections-api-openapi.yml
- filename: viewsmeet-com-experiments-api-openapi.yml
  format: yaml
  label: ViewsMeet Experiments API
  slug: viewsmeet-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-experiments-api-openapi.yml
- filename: viewsmeet-com-mcp-api-openapi.yml
  format: yaml
  label: ViewsMeet MCP API
  slug: viewsmeet-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-mcp-api-openapi.yml
- filename: viewsmeet-com-personality-api-openapi.yml
  format: yaml
  label: ViewsMeet Personality API
  slug: viewsmeet-com-personality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-personality-api-openapi.yml
claim_count: 3
description: ''
doc:
  announcement_channels:
  - channel: header
    text: before removing a published version, ViewsMeet will document the replacement and advertise deprecation and sunset timing in response headers
  breaking_change_definition:
    text: null
  headers:
    deprecation: true
    sunset: true
    text: advertise deprecation and sunset timing in response headers
  minimum_notice:
    period: null
    text: null
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: Stable REST operations use the /api/v1/ prefix.
    value: /api/v1/ path prefix
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: ViewsMeet
provenance_date: '2026-11-10'
provider_name: ViewsMeet
provider_slug: viewsmeet-com
slug: viewsmeet-com-deprecation-policy
source_date: '2026-11-10'
source_filename: viewsmeet-com-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://viewsmeet.com/developers#versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: ViewsMeet\naid: viewsmeet-com\nurl: https://viewsmeet.com/developers#versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: header\n  text: before removing a published version, ViewsMeet will document the replacement and advertise deprecation and\n    sunset timing in response headers\nheaders:\n  deprecation: true\n  sunset: true\n  text: advertise deprecation and sunset timing in response headers\nversioning_scheme:\n  value: /api/v1/ path prefix\n  text: Stable REST operations use the /api/v1/\
  \ prefix.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/viewsmeet-com/deprecation/viewsmeet-com-deprecation-policy.yml
stated_fields:
- announcement_channels
- headers
- versioning_scheme
summary_line: 3 quoted statements, read from ViewsMeet's own page on 2026-11-10.
synthetic: false
tags:
- Social
- Games
- Personality Assessment
- Surveys & Polls
- Agent-Native
- MCP
- A2A
- Research
- Psychology
- Consumer
- Cloudflare Workers
---
