---
api_specs:
- filename: corti-transcribe-asyncapi.json
  format: json
  label: Corti Speech to Text API
  slug: corti-speech-to-text-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/corti/asyncapi/corti-transcribe-asyncapi.json
- filename: corti-stream-asyncapi.json
  format: json
  label: Corti Ambient Documentation API
  slug: corti-ambient-documentation-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/corti/asyncapi/corti-stream-asyncapi.json
claim_count: 5
description: ''
doc:
  announcement_channels:
  - channel: header
    text: Communicate the upcoming change in response headers for the affected endpoint
  - channel: changelog
    text: at irregular intervals post key changes in the Release Notes and Change Log
  - channel: dashboard
    text: A message will be shown when signed into Corti Console
  breaking_change_definition:
    text: The change removes an existing response field.
  headers:
    deprecation: null
    sunset: null
    text: The header will reference a URL where we communicate the change here on docs.corti.ai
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
name: Corti
provenance_date: '2026-11-09'
provider_name: Corti
provider_slug: corti
slug: corti-deprecation-policy
source_date: '2026-11-09'
source_filename: corti-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://docs.corti.ai/release-notes/change-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Corti\naid: corti\nurl: https://docs.corti.ai/release-notes/change-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: null\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: header\n  text: Communicate the upcoming change in response headers for the affected endpoint\n- channel: changelog\n  text: at irregular intervals post key changes in the Release Notes and Change Log\n- channel: dashboard\n  text: A message will be shown when signed into Corti Console\nheaders:\n  deprecation: null\n  sunset: null\n  text: The header will reference a URL where\
  \ we communicate the change here on docs.corti.ai\nversioning_scheme:\n  value: null\n  text: null\nbreaking_change_definition:\n  text: The change removes an existing response field.\n"
source_yaml_url: https://artifacts.apis.io/corti/deprecation/corti-deprecation-policy.yml
stated_fields:
- announcement_channels
- headers
- breaking_change_definition
summary_line: 5 quoted statements, read from Corti's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Artificial Intelligence
- Speech-to-Text
- Medical Coding
- Clinical Documentation
- Agents
- Machine Learning
- Real-Time
---
