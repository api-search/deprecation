---
api_specs:
- filename: voxplo-ai-agent-api-openapi.yml
  format: yaml
  label: Voxplo Agent API
  slug: voxplo-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxplo-ai/openapi/voxplo-ai-agent-api-openapi.yml
claim_count: 7
description: ''
doc:
  announcement_channels:
  - channel: email
    text: by email to every account holding an agent API key
  - channel: changelog
    text: in the changelog below
  - channel: header
    text: on the API itself, where the deprecated route starts carrying these headers on every response
  breaking_change_definition:
    text: 'Breaking changes only ever ship under a new major version ( /v2 ). They are: Removing or renaming an endpoint, a request field, or a response field.'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 90 days
    text: we announce it at least 90 days before the sunset date
  support_window:
    period: null
    text: The prior version keeps working through the whole sunset window.
  versioning_scheme:
    text: The API is versioned in the URL path. The current version is v1
    value: URL path major version
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Voxplo
provenance_date: '2026-11-10'
provider_name: Voxplo
provider_slug: voxplo-ai
slug: voxplo-ai-deprecation-policy
source_date: '2026-11-10'
source_filename: voxplo-ai-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://www.voxplo.ai/docs/agent-api/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Voxplo\naid: voxplo-ai\nurl: https://www.voxplo.ai/docs/agent-api/versioning\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: we announce it at least 90 days before the sunset date\nsupport_window:\n  period: null\n  text: The prior version keeps working through the whole sunset window.\nannouncement_channels:\n- channel: email\n  text: by email to every account holding an agent API key\n- channel: changelog\n  text: in the changelog below\n- channel: header\n  text: on the API itself, where the deprecated route starts carrying these headers on every response\nheaders:\n  deprecation:\
  \ null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path major version\n  text: The API is versioned in the URL path. The current version is v1\nbreaking_change_definition:\n  text: 'Breaking changes only ever ship under a new major version ( /v2 ). They are: Removing or renaming an endpoint,\n    a request field, or a response field.'\n"
source_yaml_url: https://artifacts.apis.io/voxplo-ai/deprecation/voxplo-ai-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 7 quoted statements, read from Voxplo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Voice
- MCP
---
