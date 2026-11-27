---
api_specs:
- filename: rtcstats-rtcstats-api-api-openapi.yml
  format: yaml
  label: rtcStats API
  slug: rtcstats-rtcstats-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtcstats/openapi/rtcstats-rtcstats-api-api-openapi.yml
claim_count: 7
description: ''
doc:
  announcement_channels:
  - channel: changelog
    text: Announcements go to the changelog , to the account owner by email, and into the OpenAPI description before they take effect.
  - channel: email
    text: to the account owner by email
  - channel: blog
    text: The release blog post for that version, under Ecosystem Updates → API & MCP.
  breaking_change_definition:
    text: Removing an endpoint, or removing a field from a response
  headers:
    deprecation: true
    sunset: true
    text: Responses carry the Deprecation and Sunset HTTP headers (RFC 9745 and RFC 8594), plus a Link header with rel="deprecation" pointing at the explanation.
  minimum_notice:
    period: Six months
    text: Six months minimum between announcing that a version is deprecated and switching it off.
  support_window:
    period: null
    text: null
  versioning_scheme:
    text: 'The API is versioned in the path: https://api.rtcstats.com/v1.0/... .'
    value: path-prefix versioning (/v1.0)
layer: deprecation_policy
layer_version: 0.1.0
layout: deprecation
method: harvested
model: claude-haiku-5-5
name: rtcStats
provenance_date: '2026-11-10'
provider_name: rtcStats
provider_slug: rtcstats
slug: rtcstats-deprecation-policy
source_date: '2026-11-10'
source_filename: rtcstats-deprecation-policy.yml
source_heading: Deprecation Policy
source_page: https://rtcstats.com/deprecation
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ndeprecation_policy: 0.1.0\nprovider: rtcStats\naid: rtcstats\nurl: https://rtcstats.com/deprecation\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nminimum_notice:\n  period: Six months\n  text: Six months minimum between announcing that a version is deprecated and switching it off.\nsupport_window:\n  period: null\n  text: null\nannouncement_channels:\n- channel: changelog\n  text: Announcements go to the changelog , to the account owner by email, and into the OpenAPI description before\n    they take effect.\n- channel: email\n  text: to the account owner by email\n- channel: blog\n  text: The release blog post for that version, under Ecosystem Updates → API\
  \ & MCP.\nheaders:\n  deprecation: true\n  sunset: true\n  text: Responses carry the Deprecation and Sunset HTTP headers (RFC 9745 and RFC 8594), plus a Link header with\n    rel=\"deprecation\" pointing at the explanation.\nversioning_scheme:\n  value: path-prefix versioning (/v1.0)\n  text: 'The API is versioned in the path: https://api.rtcstats.com/v1.0/... .'\nbreaking_change_definition:\n  text: Removing an endpoint, or removing a field from a response\n"
source_yaml_url: https://artifacts.apis.io/rtcstats/deprecation/rtcstats-deprecation-policy.yml
stated_fields:
- minimum_notice
- announcement_channels
- headers
- versioning_scheme
- breaking_change_definition
summary_line: 7 quoted statements, read from rtcStats's own page on 2026-11-10.
synthetic: false
tags:
- WebRTC
- Observability
- Monitoring
- Debugging
- Real-Time Communication
- Video
- Voice
- Artificial Intelligence
- MCP
- Developer Tools
---
