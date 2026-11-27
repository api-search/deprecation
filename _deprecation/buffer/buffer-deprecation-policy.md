---
claim_count: 4
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Keep an eye on the @deprecated annotations in the schema, our Changelog
  - channel: other
    text: Deprecated fields include a reason that describes the replacement and when the field will be removed.
  breaking_change_definition:
    text: We won't modify or remove existing fields and types.
  headers:
    deprecation: null
    sunset: null
    text: null
  minimum_notice:
    period: null
    text: You'll always have advance notice before a field is removed.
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
name: Buffer
provenance_date: '2026-11-09'
provider_name: Buffer
provider_slug: buffer
slug: buffer-deprecation-policy
source_date: '2026-11-09'
source_filename: buffer-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://developers.buffer.com/guides/api-standards.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: Buffer\naid: buffer\nurl: https://developers.buffer.com/guides/api-standards.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: null\n  text: You'll always have advance notice before a field is removed.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: Keep an eye on the @deprecated annotations in the schema, our Changelog\n- channel: other\n  text: Deprecated fields include a reason that describes the replacement and when the field will be removed.\nheaders:\n  deprecation: null\n  sunset: null\n  text: null\nversioning_scheme:\n  value: null\n\
  \  text: null\nbreaking_change_definition:\n  text: We won't modify or remove existing fields and types.\n"
source_yaml_url: https://artifacts.apis.io/buffer/deprecation/buffer-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- breaking_change_definition
summary_line: 4 quoted statements, read from Buffer's own page on 2026-11-09.
synthetic: false
tags:
- Social Media
- Scheduling
- Analytics
- Publishing
- Content Management
- Social Media Management
- Social Media Marketing
- Marketing
- Content Scheduling
- GraphQL
- MCP
- Agents
---
