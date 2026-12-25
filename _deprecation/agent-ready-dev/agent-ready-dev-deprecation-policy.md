---
api_specs:
- filename: agent-ready-dev-mcp-api-openapi.yml
  format: yaml
  label: Agent Ready MCP API
  slug: agent-ready-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-mcp-api-openapi.yml
- filename: agent-ready-dev-nlweb-api-openapi.yml
  format: yaml
  label: Agent Ready NL Web API
  slug: agent-ready-dev-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-nlweb-api-openapi.yml
- filename: agent-ready-dev-scans-api-openapi.yml
  format: yaml
  label: Agent Ready Scans API
  slug: agent-ready-dev-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-scans-api-openapi.yml
- filename: agent-ready-dev-x402-api-openapi.yml
  format: yaml
  label: Agent Ready X402 API
  slug: agent-ready-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-ready-dev/openapi/agent-ready-dev-x402-api-openapi.yml
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: announce the deprecation in the changelog at least 90 days before removal
  - channel: other
    text: 'mark the operation deprecated: true in the OpenAPI spec'
  breaking_change_definition:
    text: null
  headers:
    deprecation: true
    sunset: true
    text: we set the Sunset and Deprecation response headers with the planned removal date
  minimum_notice:
    period: 90 days
    text: announce the deprecation in the changelog at least 90 days before removal
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: The REST API uses URL-based versioning. Stable endpoints live under /api/v1; breaking changes ship behind a new version prefix (/api/v2, …) and never on the existing one.
    value: URL-based (/api/v1, /api/v2)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Agent Ready
provenance_date: '2026-11-09'
provider_name: Agent Ready
provider_slug: agent-ready-dev
slug: agent-ready-dev-deprecation-policy
source_date: '2026-11-09'
source_filename: agent-ready-dev-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://agent-ready.dev/docs/api#versioning-and-deprecation-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Agent Ready\naid: agent-ready-dev\nurl: https://agent-ready.dev/docs/api#versioning-and-deprecation-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: announce the deprecation in the changelog at least 90 days before removal\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: announce the deprecation in the changelog at least 90 days before removal\n- channel: other\n  text: 'mark the operation deprecated: true in the OpenAPI spec'\nheaders:\n  deprecation: true\n  sunset: true\n  text: we set the Sunset and Deprecation response\
  \ headers with the planned removal date\nversioning_scheme:\n  value: URL-based (/api/v1, /api/v2)\n  text: The REST API uses URL-based versioning. Stable endpoints live under /api/v1; breaking changes ship behind\n    a new version prefix (/api/v2, …) and never on the existing one.\nbreaking_change_definition:\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/agent-ready-dev/deprecation/agent-ready-dev-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- headers
- versioning_scheme
summary_line: 5 quoted statements, read from Agent Ready's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- Agent Readiness
- Website Scanning
- Developer Tools
- MCP
- A2A
- llms.txt
- x402
- NLWeb
- Accessibility
- Agent-Native
- Australia
---
