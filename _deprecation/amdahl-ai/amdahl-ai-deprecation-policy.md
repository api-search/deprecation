---
api_specs:
- filename: amdahl-ai-api-openapi.json
  format: json
  label: Amdahl Platform API API
  slug: amdahl-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amdahl-ai/openapi/_original/amdahl-ai-api-openapi.json
claim_count: 6
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Changelog entry for every deprecation and every removal, with the tool id, the replacement, and the target date.
  - channel: other
    text: The OpenAPI spec at openapi.json is regenerated from server code on every release.
  breaking_change_definition:
    text: Removing a tool, route, or scope. Renaming a field or changing its type. Tightening a previously-loose validator (making an optional field required, adding a format constraint). Changing the meaning of an error code.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: 90 days
    text: 90 days minimum notice for any breaking change to a stable tool.
  support_window:
    period: null
    text: Breaking changes get a 90-day deprecation window and a changelog entry.
  versioning_scheme:
    text: Amdahl ships the platform behind a version prefix and a per-tool stability tier
    value: URL path prefix
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: Amdahl
provenance_date: '2026-11-09'
provider_name: Amdahl
provider_slug: amdahl-ai
slug: amdahl-ai-deprecation-policy
source_date: '2026-11-09'
source_filename: amdahl-ai-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.amdahl.ai/versioning
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Amdahl\naid: amdahl-ai\nurl: https://docs.amdahl.ai/versioning\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: 90 days\n  text: 90 days minimum notice for any breaking change to a stable tool.\nsupport_window:\n  period: null\n  text: Breaking changes get a 90-day deprecation window and a changelog entry.\nannouncement_channels:\n- channel: changelog\n  text: Changelog entry for every deprecation and every removal, with the tool id, the replacement, and the target\n    date.\n- channel: other\n  text: The OpenAPI spec at openapi.json is regenerated from server code on every release.\nheaders:\n\
  \  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: URL path prefix\n  text: Amdahl ships the platform behind a version prefix and a per-tool stability tier\nbreaking_change_definition:\n  text: Removing a tool, route, or scope. Renaming a field or changing its type. Tightening a previously-loose validator\n    (making an optional field required, adding a format constraint). Changing the meaning of an error code.\n"
source_yaml_url: https://artifacts.apis.io/amdahl-ai/deprecation/amdahl-ai-deprecation-policy.yml
stated_fields:
- minimum_notice
- support_window
- announcement_channels
- versioning_scheme
- breaking_change_definition
summary_line: 6 quoted statements, read from Amdahl's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- Automation
- GPT
- Plugins
---
