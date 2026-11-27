---
api_specs:
- filename: whisper-online-a2a-api-openapi.yml
  format: yaml
  label: Whisper Security A2a API
  slug: whisper-online-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-a2a-api-openapi.yml
- filename: whisper-online-checkpoint-api-openapi.yml
  format: yaml
  label: Whisper Security Checkpoint API
  slug: whisper-online-checkpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-checkpoint-api-openapi.yml
- filename: whisper-online-consistency-api-openapi.yml
  format: yaml
  label: Whisper Security Consistency API
  slug: whisper-online-consistency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-consistency-api-openapi.yml
- filename: whisper-online-inclusion-api-openapi.yml
  format: yaml
  label: Whisper Security Inclusion API
  slug: whisper-online-inclusion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-inclusion-api-openapi.yml
- filename: whisper-online-menu-api-openapi.yml
  format: yaml
  label: Whisper Security Menu API
  slug: whisper-online-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-menu-api-openapi.yml
- filename: whisper-online-query-api-openapi.yml
  format: yaml
  label: Whisper Security Query API
  slug: whisper-online-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-query-api-openapi.yml
- filename: whisper-online-tile-api-openapi.yml
  format: yaml
  label: Whisper Security Tile API
  slug: whisper-online-tile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-tile-api-openapi.yml
- filename: whisper-online-verify-identity-api-openapi.yml
  format: yaml
  label: Whisper Security Verify Identity API
  slug: whisper-online-verify-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-verify-identity-api-openapi.yml
- filename: whisper-online-well-known-api-openapi.yml
  format: yaml
  label: Whisper Security .well Known API
  slug: whisper-online-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisper-online/openapi/whisper-online-well-known-api-openapi.yml
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: This page logs changes to the MCP connector specifically
  breaking_change_definition:
    text: 'Only three things break one that was working: Removing or renaming a tool.'
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: It is announced here before it is removed , not alongside the removal, so a client that reads this page has warning rather than a post-mortem.
  support_window:
    period: null
    text: The overlap is stated in the announcement itself , per change, because how long an old shape can be kept alive depends on what it is.
  versioning_scheme:
    text: null
    value: null
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Whisper Security
provenance_date: '2026-11-10'
provider_name: Whisper Security
provider_slug: whisper-online
slug: whisper-online-deprecation-policy
source_date: '2026-11-10'
source_filename: whisper-online-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://www.whisper.security/docs/ai/mcp/changelog
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Whisper Security\naid: whisper-online\nurl: https://www.whisper.security/docs/ai/mcp/changelog\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: It is announced here before it is removed , not alongside the removal, so a client that reads this page\n    has warning rather than a post-mortem.\nsupport_window:\n  period: null\n  text: The overlap is stated in the announcement itself , per change, because how long an old shape can be kept\n    alive depends on what it is.\nannouncement_channels:\n- channel: changelog\n  text: This page logs changes to the MCP connector specifically\nheaders:\n\
  \  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: 'Only three things break one that was working: Removing or renaming a tool.'\n"
source_yaml_url: https://artifacts.apis.io/whisper-online/deprecation/whisper-online-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- breaking_change_definition
summary_line: 4 quoted statements, read from Whisper Security's own page on 2026-11-10.
synthetic: false
tags:
- Agent Identity
- Agents
- IPv6
- DNS
- DNSSEC
- Threat Intelligence
- Security
- Egress
- A2A
- MCP
- RDAP
- Transparency Log
- Graph Database
- Agent-Native
- Netherlands
---
